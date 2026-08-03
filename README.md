# 🎸 Pulso — Metrônomo Visual

Metrônomo web feito para músicos que praticam violão e guitarra e que
precisam acompanhar o tempo **principalmente pelo visual**, com o som
como recurso opcional.

![Preview do Pulso](OIP.jpg)

## ✨ Funcionalidades

- **BPM ajustável** de 30 a 240, via botões `−`/`+`, slider ou **Tap Tempo**.
- **Pulso visual**: um círculo central pisca e aumenta a cada tempo,
  com destaque especial (cor laranja) no primeiro tempo do compasso.
- **Indicador de compasso**: pontinhos mostram em tempo real em qual
  batida do compasso você está (2/4, 3/4, 4/4 ou 6/8).
- **Contagem numérica** grande e legível de cada tempo.
- **Clique sonoro opcional**, que pode ser ligado/desligado.
- Layout responsivo, com foco de teclado visível e respeito a
  preferências de "reduzir movimento" do sistema.

## 🎨 Design

Paleta fria e escura, pensada para longas sessões de prática à noite:

| Token       | Cor       | Uso                                  |
|-------------|-----------|---------------------------------------|
| `--bg-deep` | `#0A101A` | Fundo principal                      |
| `--bg-panel`| `#101A2A` | Painéis e cartões                    |
| `--line`    | `#1D2E44` | Bordas e divisores                   |
| `--ink`     | `#DCEEF2` | Texto principal                      |
| `--pulse`   | `#2EC4CC` | Pulso normal / destaque frio         |
| `--accent`  | `#FF8C5A` | Tempo forte (1º tempo do compasso)   |

## 📁 Estrutura do projeto

```
├── index.html      # Página principal — o metrônomo em si
├── pagina.html      # Página "Como usar" com instruções
├── style.css        # Estilos e paleta de cores
├── OIP.jpg          # Imagem de capa/preview do projeto
└── README.md        # Este arquivo
```

## 🚀 Como publicar no GitHub Pages

1. Crie um repositório no GitHub e envie estes arquivos para ele.
2. No repositório, vá em **Settings → Pages**.
3. Em **Branch**, selecione `main` (ou `master`) e a pasta `/root`.
4. Salve. O GitHub vai gerar um link do tipo:
   `https://seu-usuario.github.io/nome-do-repositorio/`

## 🖥️ Como rodar localmente

Basta abrir o arquivo `index.html` diretamente no navegador —
não é necessário servidor ou instalação de dependências.

## ♿ Acessibilidade

Este projeto prioriza o **feedback visual** (cor, tamanho, contagem
numérica e indicadores de compasso) como forma principal de
acompanhar o tempo, com o som funcionando apenas como reforço
complementar.
