# neufox's Node Viewer

[English](README.md) | Português (Brasil)

[![License](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)

Visualizador interativo dos path nodes do GTA San Andreas no mapa. Clique em qualquer nó para ver as conexões dele com os nós vizinhos.

No ar em <https://nodes.itsneufox.xyz>.

## Funcionalidades

- Todos os nós de veículo e de pedestre dos arquivos `NODES*.DAT` do SA no mapa de San Andreas
- Clique em um nó para ver as informações dele e os nós conectados
- Filtros por tipo de nó, área, faixa de Z e flags de veículo
- Disponível em inglês e português (Brasil): segue o idioma do seu navegador, e o seletor **EN / PT** na barra de cima troca

## Instalação

É uma página estática, então não tem nada para instalar. Use o site no ar ou sirva localmente com Python 3:

```bash
python3 -m http.server 8080
```

Depois abra <http://localhost:8080>.

Os dados dos nós (`data/nodes.json`) já estão no repositório. Para gerar de novo a partir dos seus `NODES0.DAT`–`NODES63.DAT`, aponte o `NODES_DIR` no começo do `extract.py` para a pasta onde eles estão e rode:

```bash
python3 extract.py
```

## Uso

### O que são path nodes?

O GTA SA usa um sistema de 64 arquivos `NODES*.DAT` (um por setor de 750×750 unidades) para definir por onde veículos e pedestres podem andar. Cada nó é um ponto no espaço 3D, e as conexões entre os nós formam a malha de ruas e caminhos que o jogo usa para navegação.

Este visualizador deixa você explorar essa malha visualmente, o que ajuda a entender como funciona a rota dos NPCs, depurar os caminhos de NPC no seu servidor ou só matar a curiosidade.

### Cores dos nós (veículo)

| Cor | Tipo |
|-----|------|
| Verde | Via comum |
| Azul | Rodovia |
| Vermelho | Só veículos de emergência |
| Ciano | Barco / água |
| Amarelo | Estacionamento |
| Roxo | Caminho de pedestre |

### Dados

Dados dos nós extraídos dos arquivos `NODES0.DAT`–`NODES63.DAT` do SA com o `extract.py`. O formato está documentado na [GTAMods Wiki – Paths (GTA SA)](https://gtamods.com/wiki/Paths_(GTA_SA)).

### Formato do arquivo

Cada arquivo de nós tem um cabeçalho de 20 bytes, seguido dos nós de veículo, nós de pedestre, navi nodes e uma tabela de conexões. As coordenadas são guardadas como inteiros de 16 bits com sinal, divididos por 8 para chegar nas unidades do mundo.

## Contribuindo

### Publicando

Aumente o número `?v=` nos links de `style.css`, `i18n.js` e `app.js` no `index.html` sempre que esses arquivos mudarem: os navegadores guardam os scripts em cache por horas, e a versão faz eles baixarem os novos.

## Licença

Este projeto está licenciado sob a GNU Affero General Public License v3.0. Veja [LICENSE](LICENSE).
