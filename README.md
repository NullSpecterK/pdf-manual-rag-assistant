<div align="center">

<img src="assets/readme-banner.svg" alt="Assistente de Manuais em PDF — busca contextual em documentos" width="100%">

# Assistente de Manuais em PDF

[![Python](https://img.shields.io/badge/PYTHON-3776AB?style=for-the-badge&logo=python&logoColor=white)](./app.py)
[![Streamlit](https://img.shields.io/badge/STREAMLIT-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![FAISS](https://img.shields.io/badge/FAISS-5A3DBA?style=for-the-badge)](#como-funciona)
[![Demonstração](https://img.shields.io/badge/ABRIR-DEMONSTRA%C3%87%C3%83O-176B59?style=for-the-badge&logo=vercel&logoColor=white)](https://assistente-manuais-pdf.vercel.app/)
[![Código](https://img.shields.io/badge/C%C3%93DIGO-NullSpecterK-202832?style=for-the-badge&logo=github&logoColor=white)](https://github.com/NullSpecterK/pdf-manual-rag-assistant)

**Protótipo que localiza trechos relevantes de um PDF para apoiar respostas em português.**

</div>

## Navegação

[Visão geral](#visão-geral) · [Fluxo RAG](#como-funciona) · [Recursos](#funcionalidades-implementadas) · [Executar](#como-executar) · [Limitações](#limitações-e-cuidados)

**Categoria:** Python · Streamlit · RAG · IA generativa

**Etapa:** Protótipo funcional de estudo

## Visão geral

**Demonstração publicada:** [assistente-manuais-pdf.vercel.app](https://assistente-manuais-pdf.vercel.app/)

Aplicação em Streamlit que permite fazer perguntas em português sobre um manual em PDF. Em vez de depender apenas de uma resposta genérica do modelo, o fluxo recupera trechos do documento e os utiliza como contexto para gerar a resposta.

## Problema e proposta

Manuais extensos podem ser difíceis de consultar. O projeto experimenta uma interface de perguntas e respostas que ajuda a localizar informações relevantes no documento fornecido.

## Como funciona

1. O manual PDF é carregado e seu texto é extraído.
2. O conteúdo é dividido em trechos menores.
3. Embeddings são gerados para representar os trechos.
4. O FAISS indexa os vetores e permite a busca semântica.
5. Os trechos recuperados são enviados como contexto ao modelo de linguagem.

## Funcionalidades implementadas

- Interface de chat com Streamlit.
- Leitura de PDF com PyPDFLoader.
- Divisão do documento em trechos.
- Busca semântica com FAISS.
- Embeddings NVIDIA e modelo de chat via NVIDIA NIM.
- Respostas contextualizadas pelo conteúdo recuperado.

## Tecnologias

- Python e Streamlit
- LangChain
- FAISS
- NVIDIA NIM
- PyPDF

## Como executar

1. Na pasta do projeto, rode `python -m pip install -r requirements.txt`.
2. Configure `NVIDIA_API_KEY` em um arquivo `.env` local ou nos Secrets do ambiente de hospedagem.
3. Na mesma pasta, rode `python -m streamlit run app.py` e abra o endereço local mostrado no terminal.
4. Forneça um manual autorizado como manual.pdf na raiz.

## Limitações e cuidados

Este é um protótipo de estudo. A recuperação pode não encontrar o trecho correto e modelos de linguagem podem gerar respostas imprecisas. Confira sempre a resposta no PDF original. Não use o resultado como única fonte para decisões técnicas ou de segurança.

Nunca envie arquivos `.env` ou chaves reais ao Git.

## O que este projeto demonstra

- Construção de um fluxo RAG sobre documentos.
- Integração entre interface, embeddings, banco vetorial e modelo de linguagem.
- Organização de uma aplicação de IA em etapas compreensíveis.

Use apenas documentos com autorização para processamento externo. Os trechos recuperados são enviados ao provedor. A verificação confirma a presença literal do trecho, sem garantir a interpretação. Execute python -m unittest para os testes locais.

Ambiente de referência Windows com Python 3.12. Instale com python -m pip install --require-hashes -r requirements.txt. A lista direta fica em requirements.in. Antes de publicar em outra plataforma, gere e confira o arquivo de versões nesse destino.
