# Robô Desenhista do Campo de Futebol

Este projeto é um exercício em Python usando a biblioteca `turtle` para desenhar um campo de futebol visto de cima.

## O que o programa desenha

- contorno do campo
- linha do meio
- círculo central
- grande área esquerda e direita
- pequena área esquerda e direita
- marca de pênalti
- meia-lua da grande área
- gols
- arquibancada com torcedores
- jogadores de futebol em duas cores
- placar com texto

## Como executar

1. Abra um terminal na pasta do projeto:

```bash
cd /home/hellen/Desktop/robo_desenhista
```

2. Execute o script Python:

```bash
python3 campo_futebol.py
```

3. A janela do `turtle` irá abrir e o robô desenhará o campo automaticamente.

## Estrutura do código

- `campo_futebol.py` contém toda a lógica de desenho.
- O campo usa a escala:
  - `1 metro = 6 pixels`
- As funções principais do robô são:
  - `ir_para(x, y)`
  - `caneta_baixar()`
  - `caneta_levantar()`
  - `ponto()`
  - `circulo()`
  - `arco_centralizado()`

## Personalizações feitas

- `desenhar_arquibancada()` adiciona uma arquibancada com torcedores em amarelo e vermelho.
- `desenhar_jogadores()` coloca 6 jogadores de cada lado do campo.
- `desenhar_placar()` mostra um placar com o texto `Brasil 1 x 0 Alemanha`.

## Requisitos

- Python 3
- Biblioteca padrão `turtle`

## Observações

- A tela usada é configurada em `900x650` pixels.
- O fundo é verde para simular o gramado.
- O traço é branco para representar as linhas do campo.
