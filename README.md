📂 API Documentation Discovery Wordlist
Uma lista curada de caminhos (endpoints) padrão utilizados por frameworks modernos para expor documentação de API, especificações técnicas e interfaces de teste (playgrounds).

Esta lista é útil para:

Desenvolvedores: Verificar se documentações sensíveis estão expostas publicamente de forma não intencional.

Security Researchers / Pentesters: Fases de reconhecimento (Recon) para mapear a superfície de ataque de uma aplicação.

📋 O que está incluído?
A lista cobre rotas comuns para as seguintes tecnologias:

Swagger / OpenAPI (2.0 & 3.0): Interfaces UI e arquivos JSON/YAML brutos (Spring Boot, .NET, Node.js).

Python Frameworks: Rotas padrão do FastAPI, Flask e Django.

GraphQL: Interfaces como GraphiQL, Playground, Altair e Apollo.

Outros: Spring Actuator, WADL e arquivos de ajuda legados.

🚀 Como usar
Salve a lista como api_wordlist.txt e utilize com sua ferramenta de fuzzing preferida.

Usando com FFUF
O Ffuf é uma ferramenta rápida de fuzzing web.

Bash

ffuf -u https://alvo.com.brFUZZ -w api_wordlist.txt -mc 200,403
-mc 200,403: Filtra apenas respostas com status 200 (OK) ou 403 (Proibido - indica que o arquivo existe).

Usando com Gobuster
O Gobuster é uma ferramenta clássica para força bruta de diretórios.

Bash

gobuster dir -u https://alvo.com.br -w api_wordlist.txt -t 20
Usando com Dirb
Bash

dirb https://alvo.com.br api_wordlist.txt
📄 A Lista (api_wordlist.txt)
Copie o conteúdo abaixo para o seu arquivo de texto:

Plaintext

/swagger-ui.html
/swagger-ui/index.html
/swagger/index.html
/swagger/v1/swagger.json
/api/docs
/docs
/v2/api-docs
/v3/api-docs
/api-docs
/swagger.json
/swagger.yaml
/openapi.json
/openapi.yaml
/redoc
/swagger
/api/swagger.json
/graphiql
/graphql
/playground
/altair
/explorer
/actuator
/actuator/mappings
/application.wadl
/help
/api/documentation
⚠️ Aviso Legal (Disclaimer)
Esta lista deve ser utilizada apenas para fins educacionais, testes de segurança em sistemas próprios ou em sistemas para os quais você possui autorização explícita para auditar. O autor não se responsabiliza pelo mau uso das informações aqui contidas.
