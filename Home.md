# NOM

## Парсер

Что такое парсинг? -- Парсинг - это преобразование входного потока токенов в структурированный набор данных. Что такое парсер? -- Cущность, которая выявляет структуру из потока.

Если рассматривать парсер как функцию, то мы моглм бы описать её как:

```rust
fn parser(input: Input) -> Result<(Input, ParsingResult), Error>
```

В качестве возвращаемого значения мы получаем либо остаток потока и полученную структуру, либо ошибку. В первом приближении мы можем в качестве ошибки вернуть весь входной поток, тогда абстрактная сигнатура будет выглядеть как:

```rust
fn parser(input: Input) -> Result<(Input, ParsingResult), Input>
```

А для конкретных строковых данных может выглядеть как:

```rust
fn parser(input: &str) -> Result<(&str, ParsingResult), &str>
```

Попытаемся реализовать парсер, который парсит произвольный `char` из строки:

```rust
fn anychar(source: &str) -> Result<(&str, char), &str> {
    match source.chars().next() {
        Some(result) => Ok((&source[1..], result)),
        None => Err(source),
    }
}
```

Проверяем, что он делает то, что мы от него ожидаем:

```rust
#[test]
fn anychar_test() {
    assert_eq!(anychar("abc"), Ok(("bc", 'a')));
    assert_eq!(anychar(""), Err(""));
}
```

Это хорошо, но недостаточно гибко. Давайте напишем функцию, которая будет создавать парсер определённого символа:

```rust
fn exact_char_parser(char_value: char) -> impl Fn(&str) -> Result<(&str, char), &str> {
    move |source| {
        let (rest, extracted) = anychar(source)?;
        if extracted == char_value {
            Ok((rest, extracted))
        } else {
            Err(source)
        }
    }
}
```

Протестируем ожидаемое поведение следующим кодом:

```rust
#[test]
fn exact_char_parser_test() {
    let parser = exact_char_parser('a');
    assert_eq!(parser("abc"), Ok(("bc", 'a')));
    assert_eq!(parser("bac"), Err("bac"));
}
```

## Комбинатор

Кодом выше мы попробовали написать парсер и генератор парсера. Но что на счёт комбинирования генераторов? Допустим, мы хотим комбинатор, который получает на вход два парсер-генератора и возвращает парсер генератор, которые последовательно применяет оба парсер-генератора. Выглядеть оно должно следующим образом:

```rust
fn pair<Parser1, Parser2, Result1, Result2>(
    parser_1: Parser1,
    parser_2: Parser2,
) -> impl Fn(&str) -> Result<(&str, (Result1, Result2)), &str>
where
    Parser1: Fn(&str) -> Result<(&str, Result1), &str>,
    Parser2: Fn(&str) -> Result<(&str, Result2), &str>,
{
    move |source| {
        let (rest, first_result) = parser_1(source)?;
        let (rest, second_result) = parser_2(rest)?;
        Ok((rest, (first_result, second_result)))
    }
}
```

Протестировать его мы можем следующим кодом:

```rust
#[test]
fn pair_test() {
    let first_parser = exact_char_parser('A');
    let second_parser = anychar;
    let paired_parsers = pair(first_parser, second_parser);

    assert_eq!(paired_parsers("Abc"), Ok(("c", ('A', 'b'))));
    assert_eq!(paired_parsers("abc"), Err("abc"));
}
```

## Полезные отступления

Код выше получился довольно шумным за счёт бойлерплейта, попытаемся это исправить. Для начала, обобщим результат парсинга:

```rust
pub type IResult<'a, ParseResult> = Result<(&'a str, ParseResult), &'a str>;
```

После можно обобщить сам парсер, сделав для него отдельный трейт:

```rust
pub trait Parser<'a, ParseResult> {
    fn parse(&self, source: &'a str) -> IResult<'a, ParseResult>;
}
```

Писать ручное определение этого трейта для каждой функции-парсера не круто. К счастью, и тут мы можем обощить:

```rust
impl<'a, ParseResult, F> Parser<'a, ParseResult> for F
where
    F: Fn(&'a str) -> IResult<ParseResult>
{
    fn parse(&self, source: &'a str) -> IResult<'a, ParseResult> {
        self(source)
    }
}
```

Таким образом определение `pair` можно переписать следующим образом:

```rust
pub fn pair<'a, Parser1: Parser<'a, Result1>, Parser2: Parser<'a, Result2>, Result1, Result2>(
    parser_1: Parser1,
    parser_2: Parser2,
) -> impl Parser<'a, (Result1, Result2)> {
    move |source| {
        let (rest, first_result) = parser_1.parse(source)?;
        let (rest, second_result) = parser_2.parse(rest).map_err(|_| source)?;
        Ok((rest, (first_result, second_result)))
    }
}
```

Тесты проходят с небольшими изменениями:

```rust
#[test]
fn pair_test() {
    let first_parser = exact_char_parser('A');
    let second_parser = anychar;
    let paired_parsers = pair(first_parser, second_parser);

    assert_eq!(paired_parsers.parse("Abc"), Ok(("c", ('A', 'b'))));
    assert_eq!(paired_parsers.parse("abc"), Err("abc"));
}
```

## Изменение типа результата

Определим полезный комбинатор под названием `map`, который выглядит следующим образом:

```rust
fn map<'a, R, P: Parser<'a, R>, FR, F: Fn(R) -> FR>(parser: P, function: F) -> impl Parser<'a, FR> {
    move |source| {
        parser
            .parse(source)
            .map(|(rest, arg)| (rest, function(arg)))
    }
}
```

Его работу можно проиллюстрировать следующим тестовым примером:

```rust
#[test]
fn map_test() {
    let parser = anychar;
    let function = |c: char| c.to_ascii_uppercase();
    let combinator = map(parser, function);
    assert_eq!(combinator.parse("aa"), Ok(("a", 'A')))
}
```

## Валидация

Также нам хотелось бы иметь комбинатор для более сложной валидации данных, которые мы распарсили. Выглядеть он может следующим образом:

```rust
pub fn verify<'a, P: Parser<'a, R>, R, F: Fn(&R) -> bool>(
    parser: P,
    predicate: F,
) -> impl Parser<'a, R> {
    move |source| {
        let (rest, val) = parser.parse(source)?;
        if predicate(&val) {
            Ok((rest, val))
        } else {
            Err(source)
        }
    }
}
```

А его работа может быть проиллюстрирована следующим примером:

```rust
#[test]
fn verify_test() {
    let parser = anychar;
    let verifier = |symbol: &char| symbol.is_ascii();

    assert_eq!(verify(parser, verifier).parse("abc"), Ok(("bc", 'a')));
    assert_eq!(verify(parser, verifier).parse("🦀bc"), Err("🦀bc"));
}
```

## Nom. Шашки

API парсера, которое мы создали в главе c отступлением, фактически повторяется API парсера в NOM. В связи с этим, весь приведённый в примерах код будет работать для `nom` с поправкой на имена парсеров.

Чтобы закрепить материал, мы попробуем реализовать простой парсинг шашечной нотации, которую я взял из [приказа](http://www.consultant.ru/document/cons_doc_LAW_324086/) министерства спорта.

### Горизонтальные координаты

Сначала определим структуру, которую мы хотим получить на выходе:

```rust
#[derive(Debug, PartialEq, Eq)]
#[repr(u8)]
pub enum HorizontalPosition {
    A,
    B,
    C,
    D,
    E,
    F,
    G,
    H,
}
```

Для неё сходу можно написать наивный парсер из `char`:

```rust
pub fn try_from_char(source: char) -> Option<Self> {
    use HorizontalPosition::*;
    let result = match source {
        'a' | 'A' => A,
        'b' | 'B' => B,
        'c' | 'C' => C,
        'd' | 'D' => D,
        'e' | 'E' => E,
        'f' | 'F' => F,
        'g' | 'G' => G,
        'h' | 'H' => H,
        _ => return None,
    };

    Some(result)
}
```

Это очень лаконичный и дешёвый в плане производительности вариант, но возникнут сложности при интеграции с другими `nom`-парсерами:

```rust
pub fn dirty_pants_parser(source: &str) -> IResult<&str, Self> {
    use nom::{
        error::{make_error, ErrorKind},
        Err::Error as NomError,
    };

    let (rest, _spaces) = nom::character::complete::space0(source)?;
    let (rest, raw) = nom::character::complete::anychar(rest)?;

    match Self::try_from_char(raw) {
        Some(result) => Ok((rest, result)),
        // Здесь вылезает вся неаккуратность подхода с собственными парсерами,
        // а именно интеграция их в комбинаторную структуру.
        None => Err(NomError(make_error(source, ErrorKind::Verify))),
    }
}
```

Если использовать `nom`, то парсер может иметь следующий вид:

```rust
pub fn parse(source: &str) -> IResult<&str, Self> {
    use HorizontalPosition::*;
    use nom::{branch::alt, bytes::complete::tag, combinator::map};
    alt((
        map(alt((tag("a"), tag("A"))), |_| A),
        map(alt((tag("b"), tag("B"))), |_| B),
        map(alt((tag("c"), tag("C"))), |_| C),
        map(alt((tag("d"), tag("D"))), |_| D),
        map(alt((tag("e"), tag("E"))), |_| E),
        map(alt((tag("f"), tag("F"))), |_| F),
        map(alt((tag("g"), tag("G"))), |_| G),
        map(alt((tag("h"), tag("H"))), |_| H),
    ))(source)
}
```

В старых версиях `nom` (до седьмой), можно было использовать макрос:

```rust
named!(pub horizontal_position_parser<&str, HorizontalPosition>, alt!(
        alt!(tag!("a") | tag!("A")) => { |_: &str| HorizontalPosition::A } |
        alt!(tag!("b") | tag!("B")) => { |_| HorizontalPosition::B } |
        alt!(tag!("c") | tag!("C")) => { |_| HorizontalPosition::C } |
        alt!(tag!("d") | tag!("D")) => { |_| HorizontalPosition::D } |
        alt!(tag!("e") | tag!("E")) => { |_| HorizontalPosition::E } |
        alt!(tag!("f") | tag!("F")) => { |_| HorizontalPosition::F } |
        alt!(tag!("g") | tag!("G")) => { |_| HorizontalPosition::G } |
        alt!(tag!("h") | tag!("H")) => { |_| HorizontalPosition::H }
));
```

Тесты будут выглядеть следующим образом:

```rust
#[cfg(test)]
mod horizontal_position {
    use super::{horizontal_position_parser, HorizontalPosition};
    use nom::IResult;
    use test_case::test_case;

    #[test_case("a7" => IResult::Ok(("7", HorizontalPosition::A)); "simple lowercase test")]
    #[test_case("A7" => IResult::Ok(("7", HorizontalPosition::A)); "simple uppercase test")]
    #[test_case("c" => IResult::Ok(("", HorizontalPosition::C)); "simple single character test")]
    #[test_case("9" => matches IResult::Err(_); "simple error-causing test")]
    fn macro_parser(source: &str) -> IResult<&str, HorizontalPosition> {
        horizontal_position_parser(source)
    }

    #[test_case("a7" => IResult::Ok(("7", HorizontalPosition::A)); "simple lowercase test")]
    #[test_case("A7" => IResult::Ok(("7", HorizontalPosition::A)); "simple uppercase test")]
    #[test_case("c" => IResult::Ok(("", HorizontalPosition::C)); "simple single character test")]
    #[test_case("9" => matches IResult::Err(_); "simple error-causing test")]
    fn function_parser(source: &str) -> IResult<&str, HorizontalPosition> {
        HorizontalPosition::parse(source)
    }

    #[test_case("a7" => IResult::Ok(("7", HorizontalPosition::A)); "simple lowercase test")]
    #[test_case("A7" => IResult::Ok(("7", HorizontalPosition::A)); "simple uppercase test")]
    #[test_case("c" => IResult::Ok(("", HorizontalPosition::C)); "simple single character test")]
    #[test_case("9" => matches IResult::Err(_); "simple error-causing test")]
    fn dirty_parser(source: &str) -> IResult<&str, HorizontalPosition> {
        HorizontalPosition::dirty_pants_parser(source)
    }
}
```

### Вертикальные координаты

Имеем слудующую структуру:

```rust
#[derive(Debug, PartialEq, Eq)]
pub enum VerticalPosition {
    One,
    Two,
    Three,
    Four,
    Five,
    Six,
    Seven,
    Eight,
}
```

Напишем парсер при помощи функций:

```rust
pub fn parse(source: &str) -> IResult<&str, Self> {
    use nom::{branch::alt, bytes::complete::tag, combinator::map};
    use VerticalPosition::*;

    alt((
        map(tag("1"), |_| One),
        map(tag("2"), |_| Two),
        map(tag("3"), |_| Three),
        map(tag("4"), |_| Four),
        map(tag("5"), |_| Five),
        map(tag("6"), |_| Six),
        map(tag("7"), |_| Seven),
        map(tag("8"), |_| Eight),
    ))(source)
}
```

И при помощи макросов:

```rust
named!(pub vertical_position_parser<&str, VerticalPosition>, alt!(
        tag!("1") => { |_: &str| VerticalPosition::One }   |
        tag!("2") => { |_| VerticalPosition::Two }   |
        tag!("3") => { |_| VerticalPosition::Three } |
        tag!("4") => { |_| VerticalPosition::Four }  |
        tag!("5") => { |_| VerticalPosition::Five }  |
        tag!("6") => { |_| VerticalPosition::Six }   |
        tag!("7") => { |_| VerticalPosition::Seven } |
        tag!("8") => { |_| VerticalPosition::Eight }
));
```

Тестируем:

```rust
#[cfg(test)]
mod vertical_position {
    use super::{vertical_position_parser, VerticalPosition};
    use nom::IResult;
    use test_case::test_case;

    #[test_case("4;;" => IResult::Ok((";;", VerticalPosition::Four)); "simple one-digit test")]
    #[test_case("43;" => IResult::Ok(("3;", VerticalPosition::Four)); "simple two-digit test")]
    #[test_case("" => matches IResult::Err(_); "simple error-causing test")]
    fn macro_parser(source: &str) -> IResult<&str, VerticalPosition> {
        vertical_position_parser(source)
    }

    #[test_case("4;;" => IResult::Ok((";;", VerticalPosition::Four)); "simple one-digit test")]
    #[test_case("43;" => IResult::Ok(("3;", VerticalPosition::Four)); "simple two-digit test")]
    #[test_case("" => matches IResult::Err(_); "simple error-causing test")]
    fn function_parser(source: &str) -> IResult<&str, VerticalPosition> {
        VerticalPosition::parse(source)
    }
}
```

### Позиция

Определим структуру как:

```rust
#[derive(Debug, PartialEq, Eq)]
pub struct Position {
    pub vertical: VerticalPosition,
    pub horizontal: HorizontalPosition,
}
```

Парсер как:

```rust
impl Position {
    pub fn parse(source: &str) -> IResult<&str, Self> {
        let (rest, _spaces) = nom::character::complete::space0(source)?;
        let (rest, horizontal) = horizontal_position_parser(rest)?;
        let (rest, vertical) = VerticalPosition::parse(rest)?;
        Ok((
            rest,
            Position {
                vertical,
                horizontal,
            },
        ))
    }
}
```

Протестируем:

```rust
#[cfg(test)]
mod entire_position {
    use super::{HorizontalPosition::*, Position, VerticalPosition::*};
    use nom::IResult;
    use test_case::test_case;

    #[test_case("a5 : f8" => IResult::Ok((" : f8", Position { vertical: Five, horizontal: A })); "simple position parse test")]
    #[test_case("  a5" => IResult::Ok(("", Position { vertical: Five, horizontal: A })); "test with whitespace")]
    #[test_case("5a" => matches IResult::Err(_); "simple error-causing test")]
    fn basic(source: &str) -> IResult<&str, Position> {
        Position::parse(source)
    }
}
```

### Ход

Определим структуру следующим образом:

```rust
#[derive(Debug, Eq, PartialEq)]
pub struct Move {
    pub departure: Position,
    pub destination: Position,
}
```

Наивный парсер полной и короткой нотации следующим образом:

```rust
impl Move {
    pub fn full_move_parse<'a>(source: &'a str, delimiter: &str) -> IResult<&'a str, Self> {
        let (rest, departure) = Position::parse(source)?;
        let (rest, _delimiter) = nom::bytes::complete::tag(delimiter)(rest)?;
        let (rest, destination) = Position::parse(rest)?;
        Ok((
            rest,
            Self {
                departure,
                destination,
            },
        ))
    }

    pub fn short_notation_parse(source: &str, departure: VerticalPosition) -> IResult<&str, Self> {
        let (rest, _spaces) = nom::character::complete::space0(source)?;
        let (rest, departure_horizontal) = HorizontalPosition::parse(rest)?;
        let (rest, destination_horizontal) = HorizontalPosition::parse(rest)?;
        let (rest, destination_vertical) = VerticalPosition::parse(rest)?;

        Ok((
            rest,
            Self {
                departure: Position {
                    vertical: departure,
                    horizontal: departure_horizontal,
                },
                destination: Position {
                    vertical: destination_vertical,
                    horizontal: destination_horizontal,
                },
            },
        ))
    }
}
```

Тесты следующим образом:

```rust
#[cfg(test)]
mod full_notation_move {
    use super::{Move, Position};
    use crate::{
        HorizontalPosition::*,
        VerticalPosition::{self, *},
    };
    use nom::IResult;
    use test_case::test_case;

    #[test_case(" e3-d4", "-" => IResult::Ok(("", Move {
        departure: Position { horizontal: E, vertical: Three },
        destination: Position { horizontal: D, vertical: Four },
    })); "simple test with front space")]
    #[test_case("e3 d4 ", " " => IResult::Ok((" ", Move {
        departure: Position { horizontal: E, vertical: Three },
        destination: Position { horizontal: D, vertical: Four },
    })); "simple test with space delimiter")]
    fn full_notation<'a>(source: &'a str, delimiter: &str) -> IResult<&'a str, Move> {
        Move::full_move_parse(source, delimiter)
    }

    #[test_case("ed4", Three => IResult::Ok(("", Move {
        departure: Position { horizontal: E, vertical: Three },
        destination: Position { horizontal: D, vertical: Four },
    })); "simple test")]
    fn short_notation(source: &str, departure: VerticalPosition) -> IResult<&str, Move> {
        Move::short_notation_parse(source, departure)
    }
}
```

## Задания для самостоятельной работы

1. Написать свою реализацию `alt`-комбинатора.
2. Написать менее наивную версию парсеров для `Move`.