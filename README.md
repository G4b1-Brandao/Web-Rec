# WebRec

## Visão Geral do Projeto

Este projeto, intitulado **WebRec**, é uma prova de conceito (PoC) para o desenvolvimento de uma solução web inteligente.  
O objetivo principal é criar um sistema capaz de **integrar-se a sensores de câmera para capturar imagens e realizar inferências a partir de modelos preditivos**.A pesquisa visa investigar e avaliar as principais questões de desempenho em soluções web modernas que lidam com dados de visão.

O projeto está na fase inicial de implementação, com foco na construção de um sistema de **upload de imagens funcional**.
 
## Funcionalidades Atuais (Versão 1.0 - PoC)

- **Upload de Imagem**: Permite que o usuário selecione uma imagem de seu dispositivo e a envie para o servidor.
- **Processamento no Backend**: O backend recebe a imagem, salva o arquivo localmente em `media/uploads/` e retorna uma resposta JSON confirmando o sucesso do upload e fornecendo o link de acesso à imagem salva.
- **Interface Simples**: Frontend minimalista para demonstrar o fluxo de dados do upload e exibir o feedback do servidor.

## Tecnologias Utilizadas

### Frontend
- **React.js**: Biblioteca JavaScript para construção de interfaces de usuário com arquitetura baseada em componentes reutilizáveis.
- **React Native**: Tecnologia para desenvolvimento de aplicações mobile.

### Backend
- **Django**: Framework web de alto nível em Python, utilizado para desenvolvimento do servidor e gestão da lógica de negócio da aplicação.
- **Django REST Framework**: Ferramenta para construir APIs RESTful, facilitando a comunicação entre frontend e backend.

## Próximos Passos

1.**Integração com a Engine de Inferência**: O backend enviará as imagens recebidas para um modelo de inteligência artificial pré-treinado para gerar predições.

2.**Avaliação de Desempenho**: Testes de carga serão realizados para avaliar o desempenho da solução em cenários complexos, como a inferência de modelos de IA e a sincronização com dispositivos.

3.**Desenvolvimento Mobile**: Extensão da interface para dispositivos móveis usando React Native.
