# WebRec

## Visão Geral do Projeto

Este projeto, intitulado **WebRec**, é uma prova de conceito (PoC) para o desenvolvimento de uma solução web inteligente.  
O objetivo principal é criar um sistema capaz de **integrar-se a sensores de câmera para capturar imagens e realizar inferências a partir de modelos preditivos**. [cite_start]A pesquisa visa investigar e avaliar as principais questões de desempenho em soluções web modernas que lidam com dados de visão[cite: 41, 42].

O projeto está na fase inicial de implementação, com foco na construção de um sistema de **upload de imagens funcional**.

## Funcionalidades Atuais (Versão 1.0 - PoC)

- **Upload de Imagem**: Permite que o usuário selecione uma imagem de seu dispositivo e a envie para o servidor.
- **Processamento no Backend**: O backend recebe a imagem, salva o arquivo localmente em `media/uploads/` e retorna uma resposta JSON confirmando o sucesso do upload e fornecendo o link de acesso à imagem salva.
- **Interface Simples**: Frontend minimalista para demonstrar o fluxo de dados do upload e exibir o feedback do servidor.

## Tecnologias Utilizadas

### Frontend
- [cite_start]**React.js**: Biblioteca JavaScript para construção de interfaces de usuário com arquitetura baseada em componentes reutilizáveis[cite: 72, 131].
- [cite_start]**React Native**: Tecnologia para desenvolvimento de aplicações mobile[cite: 173].

### Backend
- **Django**: Framework web de alto nível em Python, utilizado para desenvolvimento do servidor e gestão da lógica de negócio da aplicação.
- **Django REST Framework**: Ferramenta para construir APIs RESTful, facilitando a comunicação entre frontend e backend.

## Próximos Passos

1. [cite_start]**Integração com a Engine de Inferência**: O backend enviará as imagens recebidas para um modelo de inteligência artificial pré-treinado para gerar predições[cite: 198, 201].
2. [cite_start]**Avaliação de Desempenho**: Testes de carga serão realizados para avaliar o desempenho da solução em cenários complexos, como a inferência de modelos de IA e a sincronização com dispositivos[cite: 215].
3. **Desenvolvimento Mobile**: Extensão da interface para dispositivos móveis usando React Native.
