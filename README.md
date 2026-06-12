# Melanina — Cerveja Artesanal

Site do **Projeto Melanina**, desenvolvido como laboratório prático na disciplina de Engenharia de Produção do SENAC. O projeto une o desenvolvimento de uma cerveja artesanal — receita, processo produtivo, branding e análise mercadológica — a um **sistema eletrônico automatizado** de monitoramento e controle de temperatura de fermentação.

🔗 **Site publicado:** https://daniellemtiyoda-byte.github.io/melanina/

## Sobre o projeto

O mercado de cervejas artesanais é um dos segmentos que mais crescem no Brasil, exigindo alto padrão de qualidade e reprodutibilidade. O projeto simula o ciclo completo de lançamento de um produto: desde o desenvolvimento da receita e o controle do processo produtivo até a identidade visual e a análise de mercado.

Além da produção da cerveja, a equipe projetou e construiu um sistema de automação para monitoramento e controle de temperatura durante a fermentação, composto por:

- Microcontrolador **ESP32**
- Sensor de temperatura **DS18B20**
- Módulo relé (controle por histerese)
- Display **LCD 16x2** via I2C
- Envio dos dados de leitura via Wi-Fi para uma planilha do Google Sheets

## Estrutura do site

O site é uma página única (`index.html`), organizada nas seções:

- **Sobre o Projeto** — contexto e objetivos
- **O Produto** — insumos e ficha técnica da cerveja
- **Produção** — etapas do processo produtivo, com galeria de fotos
- **Resultados** — dashboard com dados do lote produzido
- **Técnico** — sistema de automação (ESP32), fluxogramas e código-fonte
- **Colaboradores** — equipe do projeto
- **Patrocinadores** — instituições e empresas apoiadoras

## Estrutura de arquivos

```
index.html              Página principal (HTML + CSS + JS embutidos)
assets/
├── documentacao/        PDFs: artigo científico, slides e dashboard
├── fluxogramas/          Diagramas do circuito e da programação
├── galeria/              Fotos do processo de montagem do sistema
├── membros/              Fotos da equipe
├── processo/             Fotos das etapas de produção da cerveja
├── logo.png, Senac_logo.png, faz_tua_ceva.png, ilac.png
                          Logos do projeto e patrocinadores
```

## Equipe

- Bruna Vitória Silva Santos — Produção & Documentação
- Danielle Monteiro Tiyoda — Produção & Branding
- Felipe de Almeida Batista — Eletrônica & Sistemas
- Mariana Araujo Welsh da Silva — Branding & Identidade Visual
- Rodrigo Marques Ferreira Viggiano — Eletrônica & Dashboard
- Vinicius Dlucca Corrêa Garcia Roque — Documentação & Site

## Como executar localmente

O site não depende de build nem de servidor — basta abrir o arquivo `index.html` em um navegador, ou servir a pasta com qualquer servidor estático:

```bash
npx serve .
```

## Tecnologias

- HTML5, CSS3 (Grid/Flexbox, custom properties) e JavaScript puro
- C++ (Arduino IDE) para o firmware do ESP32
- GitHub Pages para hospedagem
