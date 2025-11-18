# 📂 API Documentation Discovery Wordlist

Uma lista curada de caminhos (endpoints) padrão utilizados por frameworks modernos para expor documentação de API, especificações técnicas e interfaces de teste (playgrounds).

Esta lista é útil para:
* **Desenvolvedores:** Verificar se documentações sensíveis estão expostas publicamente de forma não intencional.
* **Security Researchers / Pentesters:** Fases de reconhecimento (Recon) para mapear a superfície de ataque de uma aplicação.

## 📋 O que está incluído?

A lista cobre rotas comuns para as seguintes tecnologias:
* **Swagger / OpenAPI (2.0 & 3.0):** Interfaces UI e arquivos JSON/YAML brutos (Spring Boot, .NET, Node.js).
* **Python Frameworks:** Rotas padrão do FastAPI, Flask e Django.
* **GraphQL:** Interfaces como GraphiQL, Playground, Altair e Apollo.
* **Outros:** Spring Actuator, WADL e arquivos de ajuda legados.

## 🚀 Como usar

Salve a lista de rotas em um arquivo chamado `api_wordlist.txt` e utilize com sua ferramenta de fuzzing preferida.

### Usando com FFUF
O [Ffuf](https://github.com/ffuf/ffuf) é uma ferramenta rápida de fuzzing web.

```bash
ffuf -u [https://alvo.com.brFUZZ](https://alvo.com.brFUZZ) -w api_wordlist.txt -mc 200,403
