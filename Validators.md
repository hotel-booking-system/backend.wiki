## Validações Personalizadas com Java Spring

### Validação

A validação garante que os dados de entrada de uma aplicação atendam a requisitos específicos. Isso pode ser feito usando anotações de validação do Spring ou criando anotações personalizadas.

### Anotação

Uma anotação é um marcador que pode ser aplicado a classes, métodos, campos e outros elementos de código. No contexto de validação, as anotações definem as regras que os dados devem seguir.

### Exemplo

Anotação `@MinLength` valida se um campo String possui no mínimo 3 caracteres.

```java
@MinLength
private String name;
```

### ConstraintValidator

A classe `ConstraintValidator` implementa a lógica de validação para uma anotação específica. No exemplo acima, a classe `MinLengthValidator` valida se o valor da String é `null` ou se o tamanho é menor que o valor mínimo.

```java
public class MinLengthValidator implements ConstraintValidator<MinLength, String> {

    private int minLength;

    @Override
    public void initialize(MinLength constraintAnnotation) {
        this.minLength = constraintAnnotation.value();
    }

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        return value != null && value.length() >= minLength;
    }

}
```

### Detalhes da Anotação

* `@Documented`: informa que a anotação deve ser documentada.
* `@Constraint`: define a anotação como uma constraint.
* `validatedBy`: referencia a classe que implementa a lógica de validação.
* `Target`: define os elementos onde a anotação pode ser aplicada.
* `Retention`: define o tempo de vida da anotação.

### Benefícios

* Código mais limpo e legível.
* Regras de validação centralizadas e reutilizáveis.
* Melhora a qualidade dos dados da aplicação.
