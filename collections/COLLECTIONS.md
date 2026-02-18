## O que significa ser hashable?

Um objeto é **hashable** quando possui as seguintes características:

### Critérios principais:

1. **Hash fixo e imutável**: O objeto possui um valor de hash que permanece constante durante toda sua vida útil. Esse valor é calculado pela função `hash()` e não pode mudar.

2. **Comparabilidade**: O objeto pode ser comparado com outros objetos usando `==`. Objetos iguais (`a == b`) devem necessariamente ter o mesmo hash (`hash(a) == hash(b)`).

3. **Imutabilidade**: O objeto deve ser imutável, ou pelo menos se comportar como tal. Isso garante que seu hash não mude após ser calculado.

### Por que isso é importante?

Python utiliza o hash para armazenar e buscar objetos eficientemente em estruturas de dados como:

- **`dict`** (dicionários): As chaves devem ser hashable para que o dicionário consiga localizá-las rapidamente
- **`set`** (conjuntos): Os elementos devem ser hashable para garantir unicidade e buscas rápidas

### Exemplos:

**Hashable** ✓: `int`, `float`, `str`, `tuple`, `frozenset`

**Não-hashable** ✗: `list`, `dict`, `set` (são mutáveis)

```python
# Funciona - str e int são hashable
meu_dict = {"nome": "Ana", 1: "um"}

# Erro - list não é hashable
# meu_dict = {[1, 2]: "valor"}  # TypeError

# Solução: usar tuple ao invés de list
meu_dict = {(1, 2): "valor"}  # Funciona!
```