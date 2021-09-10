# NOM

## Парсер

Что такое парсерсинг? -- Парсинг - это преобразование входного потока символов в структурированный набор данных. Что такое парсер? -- Cущеность, которая выявляет структуру из потока.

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

## Функтор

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

## Верификация

Также нам хотелось бы иметь комбинатор для более сложной верификации данных, которые мы распарсили. Выглядеть он может следующим образом:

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

Чтобы закрепить материал, мы попробуем реализовать простой парсинг шашечной нотации 

### Горизонтальные к