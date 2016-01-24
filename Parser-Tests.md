## .tokens file format

Format:
> (_line_:_column_)_token-type_:_keyword_/_text_/_item-list_

Where:

* _line_, _column_ - line and column (indentation) numbers, one-based
* _token-type_ - the token type, without leading #, e.g. `StepLine`
* _keyword_ - matched keyword (including spaces where necessary, e.g. after `Given`), or empty
* _text_ - matched text (depending on the token type), or empty
* _item-list_ - _column_:item elements, separated by comma. Used for TagLine and TableRow (e.g. `1:@tag1,10:@tag2`)

Reference implementation: [TestTokenFormatter.cs](https://github.com/cucumber/gherkin/blob/master/dotnet/Gherkin.TokensGenerator/TestTokenFormatter.cs)

### Examples

* `Feature: Minimal` at line ` => `(1:1)FeatureLine:Feature/Minimal/`
* `@scenario_tag1 @scenario_tag2` at line 5 => `(5:1)TagLine://1:@scenario_tag1,16:@scenario_tag2`
* `      |   foo|bar|    boz    |` at line 10 => `(10:7)TableRow://11:foo,15:bar,23:boz`
* `# this is a comment` at line 30 => `(30:1)Comment:/# this is a comment/`

## .ast file format

* title keywords are not indented
* step lines are indented with two spaces
* step arguments are indented with four spaces
* no spaces, cell sizing for table rows
* DocString always delimited with triple quote (so might cause an invalid gherkin)
* tags are provided in one line
* `#language:xx` header is included if _xx_ is not `en`

Reference implementation: [TestAstFormatter.cs](https://github.com/cucumber/gherkin/blob/master/dotnet/Gherkin.AstGenerator/TestAstFormatter.cs)