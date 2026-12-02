<p align="right"><sub><a href="concepts.md">English</a> &nbsp;·&nbsp; <b>Português</b></sub></p>

# Índice de conceitos

Encontre como tratei um problema específico. Cada item aponta para o código que resolve, não só para um repositório. Os repositórios também levam esses conceitos como topics do GitHub, então os links de topics no meu perfil sempre listam todos os repositórios que os abordam.

[← Voltar ao perfil](README.pt-BR.md)

## Concorrência

- **Estado compartilhado seguro entre goroutines:** storage em memória protegido por `sync.RWMutex` (leituras em paralelo, escritas exclusivas). → [`memory.go`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/storage/memory/memory.go)
- **Detecção de race condition em toda execução:** todos os testes rodam com o race detector do Go (`go test -race`). → [`Makefile`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/Makefile)
- **Uploads paralelos sem coordenação:** as partes do multipart podem ser enviadas em qualquer ordem ou em paralelo; a ordem só é conferida na conclusão. → [`ValidateCompleteParts`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/domain/multipart.go)

## Idempotência e retentativas

- **Conclusão segura para retentar:** concluir um upload multipart duas vezes (por exemplo, depois de uma resposta perdida) devolve o arquivo salvo em vez de falhar. → [`alreadyCompleted`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/usecase/multipart.go)
- **Delete idempotente no storage**, com a regra "404 para arquivo inexistente" mantida na aplicação. → [`Files.Delete`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/usecase/files.go)

## Integridade dos dados

- **Sem buracos silenciosos:** as partes precisam ser exatamente `1..N`; conferir só a quantidade deixa passar um arquivo sem uma parte. → [`ValidateCompleteParts`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/domain/multipart.go)
- **Conteúdo conferido depois da montagem:** arquivos que não batem com o tipo declarado são apagados. → [`verifyContent`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/usecase/multipart.go)
- **Uploads abandonados limpos** por uma regra de lifecycle do bucket. → [`ConfigureAbortIncompleteUploads`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/storage/s3store/multipart.go)

## Segurança na entrada

- **Tipo detectado pelos bytes, não pelo cliente:** detecção por magic bytes; um HTML renomeado para `.png` é recusado. → [`detectContentType`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/usecase/files.go)
- **Keys geradas pelo servidor:** ID aleatório mais a extensão do tipo detectado, sem path traversal nem keys adivinháveis. → [`NewKey`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/domain/file.go)
- **Limite de tamanho antes de ler o corpo** (`http.MaxBytesReader`) e JSON estrito (campos desconhecidos são recusados). → [`handler.go`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/httpapi/handler.go) · [`multipart.go`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/httpapi/multipart.go)
- **Erros sem detalhes internos:** erros de domínio viram status HTTP; o resto vira um 500 registrado no log. → [`statusFor`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/httpapi/handler.go)

## Arquitetura

- **Ports definidos por quem os consome** (`FileStorage`, `MultipartStorage`), com adapters S3 e em memória. → [`ports.go`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/usecase/ports.go)
- **Composition root** que escolhe o adapter pela configuração (`STORAGE_DRIVER`), com graceful shutdown. → [`main.go`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/cmd/api/main.go)
- **Arquivos grandes sem passar pela API:** URLs pré-assinadas por parte; o cliente envia os bytes direto ao storage. → [`PresignUploadPart`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/storage/s3store/multipart.go)

## Estratégia de testes

- **Testes de contrato que mantêm os fakes honestos:** uma suíte roda contra o fake em memória e contra um S3 real (com as partes enviadas por PUTs reais nas URLs pré-assinadas). → [`storagetest`](https://github.com/ViniciusNoma/go-s3-upload-api/tree/main/internal/storagetest)
- **Contrato da API garantido por testes:** toda resposta dos testes HTTP é validada contra o `openapi.yaml`. → [`contract_test.go`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/httpapi/contract_test.go)
- **Testes de integração com containers descartáveis** (Testcontainers + RustFS). → [`s3_integration_test.go`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/storage/s3store/s3_integration_test.go)
- **Ponta a ponta no CI:** um script de smoke e a collection do Postman (Newman) contra a stack do Docker Compose. → [`ci.yml`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/.github/workflows/ci.yml)

## Tratamento de erros entre camadas

- **Erros de infraestrutura traduzidos em erros de domínio** (`NoSuchKey`, `NoSuchUpload`, `EntityTooSmall`). → [`mapErr`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/storage/s3store/s3.go)
