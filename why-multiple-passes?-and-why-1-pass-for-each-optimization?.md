# Conceito de Otimização Multi-Pass

## 📚 O Que Diz a Especificação

**Linha 338 do RA4_Main_File.md:**
> Implementar cada técnica de otimização como **uma passagem separada** sobre o código

**Linha 577 (Dicas de Implementação):**
> Implemente cada otimização como **uma passagem separada**

---

## 🔄 O Que é uma "Passagem" (Pass)?

Uma **passagem** (ou **pass**) é uma **travessia completa** do código intermediário (TAC) aplicando uma técnica de otimização específica.

### Analogia

Imagine que você está revisando um texto:
- **Pass 1:** Correção ortográfica
- **Pass 2:** Correção gramatical
- **Pass 3:** Melhorar clareza
- **Pass 4:** Remover redundâncias

Cada passagem foca em **um tipo específico** de melhoria e **varre o texto inteiro**.

---

## 🎯 Por Que Passagens Separadas?

### 1. Modularidade
Cada otimização é uma função independente:
```python
def constant_folding(tac):
    # Varre TAC e otimiza
    mudou = False
    for instrucao in tac:
        if pode_otimizar(instrucao):
            otimizar(instrucao)
            mudou = True
    return mudou
```

### 2. Testabilidade
Você pode testar cada otimização isoladamente:
```python
# Teste só de constant folding
tac = ["t1 = 2 + 3", "t2 = 4 * 5"]
constant_folding(tac)
assert tac == ["t1 = 5", "t2 = 20"]
```

### 3. Composição
Uma otimização pode criar oportunidades para outra.

---

## 💡 Exemplo Prático: Por Que Multi-Pass?

### TAC Original:
```
t1 = 2 + 3          # Expressão constante
t2 = t1 * 10        # Usa t1
t3 = 100            # Não usado
resultado = t2
```

### Pass 1: Constant Folding
```
t1 = 5              # ✅ 2 + 3 avaliado
t2 = t1 * 10        # Ainda não pode otimizar
t3 = 100            # Ainda não pode remover
resultado = t2
```
**Retorna:** `True` (houve mudança)

### Pass 2: Constant Propagation
```
t1 = 5
t2 = 5 * 10         # ✅ t1 substituído por 5
t3 = 100
resultado = t2
```
**Retorna:** `True` (houve mudança)

### Pass 3: Dead Code Elimination
```
t1 = 5
t2 = 5 * 10
                    # ✅ t3 removido (não usado)
resultado = t2
```
**Retorna:** `True` (houve mudança)

### Pass 4: Jump Elimination
```
t1 = 5
t2 = 5 * 10
resultado = t2
```
**Retorna:** `False` (nenhum salto para otimizar)

### Segunda Iteração - Pass 1: Constant Folding (novamente!)
```
t1 = 5
t2 = 50             # ✅ 5 * 10 avaliado (criado por propagation!)
resultado = t2
```
**Retorna:** `True` (houve mudança!)

### Segunda Iteração - Pass 2: Constant Propagation
```
t1 = 5
t2 = 50
resultado = 50      # ✅ t2 substituído por 50
```
**Retorna:** `True` (houve mudança)

### Segunda Iteração - Pass 3: Dead Code Elimination
```
                    # ✅ t1 removido (não usado)
                    # ✅ t2 removido (não usado)
resultado = 50
```
**Retorna:** `True` (houve mudança)

### Terceira Iteração - Todos os Passes
```
resultado = 50
```
**Todos retornam:** `False` (nenhuma mudança possível)

**PONTO FIXO ALCANÇADO! ✅**

---

## 🔄 Algoritmo Multi-Pass

```python
def otimizarTAC(tac):
    mudou = True
    iteracao = 0
    max_iteracoes = 100  # Segurança contra loops infinitos

    while mudou and iteracao < max_iteracoes:
        iteracao += 1
        mudou = False

        # Pass 1: Constant Folding
        if constant_folding(tac):
            mudou = True

        # Pass 2: Constant Propagation
        if constant_propagation(tac):
            mudou = True

        # Pass 3: Dead Code Elimination
        if dead_code_elimination(tac):
            mudou = True

        # Pass 4: Jump Elimination
        if jump_elimination(tac):
            mudou = True

    print(f"Convergiu em {iteracao} iterações")
    return tac
```

---

## 📊 Estrutura de Cada Pass

Cada função de otimização deve seguir este padrão:

```python
def nome_da_otimizacao(tac):
    """
    Aplica uma passagem de [nome da técnica] no TAC.

    Args:
        tac: Lista de instruções TAC (modificada in-place)

    Returns:
        bool: True se alguma mudança foi feita, False caso contrário
    """
    mudou = False

    # Varrer TAC procurando oportunidades
    i = 0
    while i < len(tac):
        instrucao = tac[i]

        if pode_otimizar(instrucao):
            aplicar_otimizacao(instrucao)
            mudou = True

        i += 1

    return mudou
```

---

## 🎯 Implementação das 4 Técnicas Como Passes

### Pass 1: Constant Folding
**O que faz:** Avalia expressões constantes
**Varre procurando:** `t1 = const1 op const2`
**Ação:** Substituir por `t1 = resultado`

### Pass 2: Constant Propagation
**O que faz:** Propaga valores constantes conhecidos
**Varre procurando:** Variáveis com valor constante conhecido
**Ação:** Substituir uso da variável pelo valor constante

### Pass 3: Dead Code Elimination
**O que faz:** Remove código não utilizado
**Varre procurando:**
- Temporários que nunca são lidos
- Código após saltos incondicionais
**Ação:** Remover instruções

### Pass 4: Jump Elimination
**O que faz:** Remove saltos redundantes
**Varre procurando:**
- `goto L1` seguido de `L1:`
- Rótulos não referenciados
**Ação:** Remover saltos/rótulos desnecessários

---

## 📈 Estatísticas do Multi-Pass

No relatório de otimizações, você deve incluir:

```markdown
## Estatísticas Multi-Pass

### Arquivo: fatorial.txt

**Iteração 1:**
- Constant Folding: 5 otimizações
- Constant Propagation: 3 otimizações
- Dead Code Elimination: 2 instruções removidas
- Jump Elimination: 1 salto removido

**Iteração 2:**
- Constant Folding: 2 otimizações
- Constant Propagation: 1 otimização
- Dead Code Elimination: 3 instruções removidas
- Jump Elimination: 0 mudanças

**Iteração 3:**
- Constant Folding: 0 mudanças
- Constant Propagation: 0 mudanças
- Dead Code Elimination: 0 mudanças
- Jump Elimination: 0 mudanças

**Convergência:** 3 iterações

**Total de Otimizações:**
- Instruções antes: 50
- Instruções depois: 35
- Redução: 30%
```

---

## ✅ Checklist de Implementação

Para o Aluno 2 (Otimização):

- [ ] **Sub-issue 2.2:** Implementar `constant_folding(tac)` como passagem separada
  - [ ] Retorna `True` se fez alguma mudança
  - [ ] Varre todo o TAC
  - [ ] Trata todos os operadores

- [ ] **Sub-issue 2.3:** Implementar `constant_propagation(tac)` como passagem separada
  - [ ] Retorna `True` se fez alguma mudança
  - [ ] Mantém mapa de valores conhecidos
  - [ ] Varre todo o TAC

- [ ] **Sub-issue 2.4:** Implementar `dead_code_elimination(tac)` como passagem separada
  - [ ] Retorna `True` se fez alguma mudança
  - [ ] Análise use-def funciona
  - [ ] Remove código inalcançável

- [ ] **Sub-issue 2.5:** Implementar `jump_elimination(tac)` como passagem separada
  - [ ] Retorna `True` se fez alguma mudança
  - [ ] Detecta saltos redundantes
  - [ ] Remove rótulos não utilizados

- [ ] **Sub-issue 2.8:** Implementar pipeline multi-pass
  - [ ] Loop while até ponto fixo
  - [ ] Chama cada pass em ordem
  - [ ] Limite de iterações (segurança)
  - [ ] Registra estatísticas de cada iteração

---

## 🚫 Erros Comuns a Evitar

### ❌ ERRADO: Fazer tudo em uma passagem
```python
def otimizar(tac):
    for instrucao in tac:
        constant_folding(instrucao)
        constant_propagation(instrucao)  # Misturado!
        dead_code_elimination(instrucao)
```

### ✅ CORRETO: Passagens separadas
```python
def otimizar(tac):
    mudou = True
    while mudou:
        mudou = False
        mudou |= constant_folding(tac)      # Pass 1
        mudou |= constant_propagation(tac)  # Pass 2
        mudou |= dead_code_elimination(tac) # Pass 3
        mudou |= jump_elimination(tac)      # Pass 4
```

---

## 📚 Referências

- **Livro do Dragão** (Compilers: Principles, Techniques, and Tools)
  - Capítulo 9: Otimização de Código
  - Seção 9.1: Otimizações Locais
  - Seção 9.5: Algoritmos de Ponto Fixo

- **Especificação RA4:**
  - Linha 338: "Implementar cada técnica de otimização como uma passagem separada"
  - Linha 577: Dicas de implementação

---

## 💡 Dica Final

O conceito de **multi-pass** é fundamental em compiladores porque:
1. Cada otimização é mais simples de implementar
2. Otimizações se complementam (uma cria oportunidades para outra)
3. Mais fácil de debugar e testar
4. Modular e extensível (fácil adicionar novas otimizações)

**Lembre-se:** Cada pass varre o TAC inteiro procurando **um tipo específico** de otimização. O multi-pass repete esse processo até nenhuma otimização ter mais efeito.

---

**Baseado em:** RA4_Main_File.md linhas 338 e 577
