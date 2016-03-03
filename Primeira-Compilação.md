# Primeira Compilação do *Scarefault*
Após preparar todo o ambiente para o *Scarefault* é necessário executá-lo pela primeira vez.

## Ambiente
Entre no ambiente preparado para o *Scarefault* pelo Vagrant.

## Executando Passo a Passo
- No terminal, execute: `$ make parse.cc`.
- No terminal, execute:`$make lex.cc`.
- Faça as seguinte alterações no arquivo `Scanner.h`:
```c++
#include "../parser/Parserbase.h"
```
```c++
public:
[...]
void setSval(Parser::STYPE__* d_val__);
```
```c++
private
[...]
Parser::STYPE__* d_val;

inline void Scanner::setSval(Parser::STYPE__ * d_val__)
{
  d_val = d_val__;
}
```
- Faça as seguintes alterações no arquivo `Parser.h`:
```c++
#include "../scanner/Scanner.h"
#include "../../generator/TestGenerator.hpp"
```
```c++
Scanner d_scanner;
Generator::TestGenerator test_generator;

public:
explicit Parser(std::istream &in = std::cin, std::ostream &out = std::cout)
```
- Faça as seguinte alterações no arquivo `Parser.ih`:
```c++
Parser:Parser(std::istream &in = std::cin, std::ostream &out = std::cout)
{
  d_scanner.setSval(&d_val__);
}
```
- No terminal, execute: `make scarefault.out`.