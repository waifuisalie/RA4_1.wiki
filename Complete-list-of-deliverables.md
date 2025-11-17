# Lista Completa de Arquivos e Relatórios - RA4

## 📊 Resumo Executivo

**Total de Arquivos:** 36 arquivos
- **Por teste:** 11 arquivos × 3 testes = 33 arquivos
- **Documentação geral:** 3 arquivos

---

## 📁 Arquivos por Teste (11 arquivos cada)

Para **cada um** dos 3 testes (fatorial.txt, fibonacci.txt, taylor.txt):

### Arquivos de Dados (7 arquivos)

| # | Arquivo | Fase | Formato | Descrição |
|---|---------|------|---------|-----------|
| 1 | `tokens.txt` | RA1 | Texto | Tokens gerados pelo analisador léxico |
| 2 | `arvore_sintatica.json` | RA2 | JSON | Árvore sintática abstrata |
| 3 | `arvore_atribuida.json` | RA3 | JSON | AST com atribuição de tipos |
| 4 | `TAC.json` | RA4 | JSON | Código de três endereços (não otimizado) |
| 5 | `TAC_otimizado.json` | RA4 | JSON | Código de três endereços (otimizado) |
| 6 | `program.s` | RA4 | Assembly | Código Assembly AVR |
| 7 | `program.hex` | RA4 | HEX | Arquivo pronto para upload no Arduino |

### Arquivos de Documentação (4 arquivos markdown)

| # | Arquivo | Responsável | Descrição |
|---|---------|-------------|-----------|
| 8 | `TAC.md` | Aluno 1 | Representação legível do TAC (linha 276 da spec) |
| 9 | `TAC_otimizado.md` | Aluno 2 | Representação legível do TAC otimizado (linha 276) |
| 10 | `relatorio_otimizacoes.md` | Aluno 2 | Relatório completo de otimizações (seção 13.5) |
| 11 | `assembly.md` | Aluno 3 | Documentação do Assembly gerado (linha 276) |

---

## 📚 Documentação Geral do Repositório (3 arquivos)

| # | Arquivo | Responsável | Descrição |
|---|---------|-------------|-----------|
| 1 | `README.md` | Aluno 4 | Documentação principal do projeto (seção 13.4) |
| 2 | `convencoes_registradores.md` | Aluno 3 | Convenções de uso de registradores AVR (linhas 149, 463) |
| 3 | `validacao_arduino.md` | Aluno 4 | Processo de validação no hardware (linha 474) |

**Opcional mas Recomendado:**
- `INTERFACES.md` - Acordo de interfaces entre alunos (baseado em TEMPLATE_INTERFACES.md)

---

## 🗂️ Estrutura de Diretórios Sugerida

```
RA4_Compiladores/
├── src/
│   ├── RA1/              # Analisador léxico
│   ├── RA2/              # Analisador sintático
│   ├── RA3/              # Analisador semântico
│   └── RA4/              # Gerador de código
│
├── tests/
│   ├── fatorial.txt      # Teste 1
│   ├── fibonacci.txt     # Teste 2
│   └── taylor.txt        # Teste 3
│
├── outputs/
│   ├── RA1/
│   │   └── tokens/
│   │       ├── fatorial_tokens.txt
│   │       ├── fibonacci_tokens.txt
│   │       └── taylor_tokens.txt
│   │
│   ├── RA2/
│   │   ├── fatorial_arvore_sintatica.json
│   │   ├── fibonacci_arvore_sintatica.json
│   │   └── taylor_arvore_sintatica.json
│   │
│   ├── RA3/
│   │   ├── fatorial_arvore_atribuida.json
│   │   ├── fibonacci_arvore_atribuida.json
│   │   └── taylor_arvore_atribuida.json
│   │
│   └── RA4/
│       ├── fatorial/
│       │   ├── TAC.json
│       │   ├── TAC.md
│       │   ├── TAC_otimizado.json
│       │   ├── TAC_otimizado.md
│       │   ├── relatorio_otimizacoes.md
│       │   ├── program.s
│       │   ├── assembly.md
│       │   └── program.hex
│       │
│       ├── fibonacci/
│       │   └── [mesmos 8 arquivos]
│       │
│       └── taylor/
│           └── [mesmos 8 arquivos]
│
├── docs/
│   ├── convencoes_registradores.md
│   ├── validacao_arduino.md
│   └── INTERFACES.md
│
├── scripts/
│   ├── build.sh          # Script de build
│   └── upload.sh         # Script de upload
│
├── README.md
└── compilador.py         # Programa principal
```

---

## 📋 Checklist de Arquivos por Responsável

### Aluno 1 (Geração de TAC)

**Para cada teste (3×):**
- [ ] `TAC.json` - Dados estruturados
- [ ] `TAC.md` - Documentação markdown

**Total:** 6 arquivos

### Aluno 2 (Otimização de TAC)

**Para cada teste (3×):**
- [ ] `TAC_otimizado.json` - Dados estruturados
- [ ] `TAC_otimizado.md` - Documentação markdown
- [ ] `relatorio_otimizacoes.md` - Relatório completo

**Total:** 9 arquivos

### Aluno 3 (Geração de Assembly)

**Para cada teste (3×):**
- [ ] `program.s` - Código Assembly
- [ ] `assembly.md` - Documentação markdown

**Geral:**
- [ ] `convencoes_registradores.md` - Convenções de registradores

**Total:** 7 arquivos

### Aluno 4 (Integração)

**Para cada teste (3×):**
- [ ] `program.hex` - Arquivo compilado

**Geral:**
- [ ] `README.md` - Documentação principal
- [ ] `validacao_arduino.md` - Validação no hardware

**Total:** 5 arquivos

**Nota:** Arquivos do RA1, RA2, RA3 (9 arquivos) são gerados automaticamente pelo código já existente.

---

## 📖 Conteúdo de Cada Arquivo Markdown

### TAC.md (Aluno 1)

```markdown
# TAC Gerado - [nome_arquivo]

## Linha X: [expressão original]
[instruções TAC]

## Estatísticas
- Total de instruções: N
- Temporários criados: N
- Rótulos: N
```

### TAC_otimizado.md (Aluno 2)

```markdown
# TAC Otimizado - [nome_arquivo]

## Linha X: [expressão original]
[instruções TAC otimizadas]

## Estatísticas
- Total de instruções: N
- Temporários criados: N
- Rótulos: N
```

### relatorio_otimizacoes.md (Aluno 2)

```markdown
# Relatório de Otimizações - [nome_arquivo]

## 1. Resumo Executivo
- Instruções antes: X
- Instruções depois: Y
- Redução: Z%
- Temporários eliminados: N

## 2. Técnicas Implementadas

### 2.1 Constant Folding
**Descrição:** [explicação]
**Exemplo:** [antes/depois]
**Impacto:** [estatísticas]

### 2.2 Constant Propagation
[mesmo formato]

### 2.3 Dead Code Elimination
[mesmo formato]

### 2.4 Eliminação de Saltos Redundantes
[mesmo formato]

## 3. Estatísticas Detalhadas
[números completos]

## 4. Análise do Impacto no Código Assembly Gerado
[análise]
```

### assembly.md (Aluno 3)

```markdown
# Código Assembly Gerado - [nome_arquivo]

## 1. Informações do Programa
- Arquivo fonte: [nome]
- Data: [data]
- Arquitetura: ATmega328P

## 2. Código Assembly Completo
```asm
[código com comentários]
```

## 3. Mapeamento TAC → Assembly

### Linha X:
**TAC:** [instruções]
**Assembly:** [instruções]

## 4. Estatísticas
- Total instruções: N
- Registradores usados: [lista]
- Tamanho: N bytes
```

### convencoes_registradores.md (Aluno 3)

```markdown
# Convenções de Registradores AVR

## 1. Visão Geral
[Descrição]

## 2. Mapa de Alocação
| Registrador | Uso | Descrição |
|-------------|-----|-----------|
| R16-R23 | Temporários | ... |
| ... | ... | ... |

## 3. Justificativa
[Razões]

## 4. Exemplos
[Exemplos práticos]
```

### validacao_arduino.md (Aluno 4)

```markdown
# Validação no Arduino Uno

## 1. Hardware
- Placa: Arduino Uno R3
- MCU: ATmega328P
- Porta: /dev/ttyACM0

## 2. Teste 1: fatorial.txt
### Upload
[comando e status]

### Resultados
[fotos, logs serial]

### Análise
[comparação esperado vs obtido]

## 3. Teste 2: fibonacci.txt
[mesmo formato]

## 4. Teste 3: taylor.txt
[mesmo formato + análise de precisão]

## 5. Evidências
- [x] Fotos
- [x] Vídeos
- [x] Logs

## 6. Conclusão
[Resumo]
```

### README.md (Aluno 4)

```markdown
# Compilador RPN para Arduino Uno - RA4

## 1. Informações Institucionais
[instituição, curso, professor, ano]

## 2. Integrantes
[lista alfabética com GitHub]

## 3. Descrição
[breve descrição do projeto]

## 4. Compilação
[instruções]

## 5. Execução
```bash
./compilador fatorial.txt
```

## 6. Build para Arduino
[passos]

## 7. Upload
[instruções]

## 8. Otimizações Implementadas
[descrição de cada uma]

## 9. Convenções de Registradores
[resumo + link]

## 10. Arquivos de Teste
[descrição de cada um]

## 11. Estrutura de Arquivos
[lista dos 11 arquivos por teste]

## 12. Exemplos
[exemplos práticos]
```

---

## ✅ Validação Final

Antes de entregar, verificar:

### Arquivos de Dados (21 arquivos)
- [ ] 3× tokens.txt
- [ ] 3× arvore_sintatica.json
- [ ] 3× arvore_atribuida.json
- [ ] 3× TAC.json
- [ ] 3× TAC_otimizado.json
- [ ] 3× program.s
- [ ] 3× program.hex

### Arquivos de Documentação (12 arquivos markdown)
- [ ] 3× TAC.md
- [ ] 3× TAC_otimizado.md
- [ ] 3× relatorio_otimizacoes.md
- [ ] 3× assembly.md

### Documentação Geral (3 arquivos)
- [ ] README.md
- [ ] convencoes_registradores.md
- [ ] validacao_arduino.md

**TOTAL:** 36 arquivos

---

## 📊 Referências na Especificação

| Arquivo | Linha/Seção na Especificação |
|---------|------------------------------|
| TAC.md, TAC_otimizado.md, assembly.md | Linha 276 |
| relatorio_otimizacoes.md | Seção 13.5 |
| README.md | Seção 13.4, linhas 457-463 |
| convencoes_registradores.md | Linhas 149, 463 |
| validacao_arduino.md | Linha 474 |

---

## 💡 Dicas de Implementação

1. **Geração Automática:** Criar funções que geram os arquivos .md automaticamente durante a compilação
2. **Templates:** Usar templates de string para os arquivos markdown
3. **Consistência:** Garantir que dados JSON e markdown tenham conteúdo consistente
4. **Estatísticas:** Calcular estatísticas durante processamento, não depois
5. **Evidências:** Tirar fotos/vídeos do Arduino DURANTE os testes, não depois

---