## Idioma
O idioma a ser utilizado no código-fonte é o inglês. É boa prática que o idioma usado no código esteja compatível com o idioma de origem da linguagem de programação. C/C++ é uma linguagem de programação em inglês, portanto, o código deve estar em inglês.

## Convenção de Nomes
 Escolha nomes significativos para as variáveis e funções.

### Classes
* Nome em `CamelCase`.
* Nomes devem iniciar com letra maiúscula.

### Funções e Variáveis
* Funções em `snake_case`.
* Funções devem iniciar com um verbo no infinitivo.
* Funções devem iniciar com letra minúscula.
* Variáveis em `snake_case`.
* Variáveis devem iniciar com letra minúscula.
* Constantes devem ser inteiramente em `UPPER_CASE`, mas mantendo o `snake_case`.

Nenhum nome deve iniciar com _underscore_. Isso evitará possíveis conflitos com nomes de variáveis usadas em bibliotecas do sistema, ou externas.

## Distinção de Parâmetros e Membros Privados
Para manter consistência na estratégia de nomes, adotou-se o seguinte padrão para os nomes de parâmetros e membros privados. Isso permite a distinção visual do tipo de variável que se está trabalhando.

* Nome de parâmetro de funções deve ter o prefixo `t_`.
* Nome de membros privados deve ter o prefixo `m_`.

## Uso do `nullptr`
Com o advento da versão C++11 foi implementado o `nullptr`. Serve para indicar um ponteiro nulo. Utilizar o `nullptr` é preferível do que o uso de `0' ou `NULL` para indicar ponteiros nulos.

## Comentários
* Evitar comentários sem significado no código. Bons comentários adicionam informações importantes e que não seriam possíveis por meio do próprio código, como explicitar a unidade de medida.
* É preferível o uso de `//` do que `/* ... */` para comentar algo.

## Regras Gerais
* **Não** utilize `using namespace`. Isso pode gerar conflitos no futuro.
* Inclua `Guards` em _header files_.
```
#ifndef	MYPROJECT_MYCLASS_HPP
#define	MYPROJECT_MYCLASS_HPP

namespace MyProject {
    class MyClass {
      // TODO: something
  };
}

#endif
```

* **Todo** bloco de código deve estar entre `{}`.
* `{}` deve iniciar uma linha abaixo do cabeçalho, e não na mesma linha.
* As linhas devem ter comprimento máximo de 80 caracteres.
* Use `""` para incluir arquivos locais.
* Inicialize as variáveis.
* **Sempre** use `namespace'.
* Use `.hpp`e `.cpp` como extensão de arquivos de código.