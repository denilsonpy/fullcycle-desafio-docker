# Full Cycle - Desafio Go

Este projeto foi desenvolvido como parte do desafio de Docker do curso Full Cycle.

A aplicação foi escrita em Go e, ao ser executada, imprime a seguinte mensagem:

```text
Full Cycle Rocks!!
```

## Imagem no Docker Hub

A imagem está disponível publicamente no Docker Hub:

https://hub.docker.com/r/0123213/fullcycle-go

## Baixar e executar a imagem

Execute o comando abaixo:

```bash
docker run --rm 0123213/fullcycle-go
```

Também é possível baixar a imagem separadamente:

```bash
docker pull 0123213/fullcycle-go
```

Depois, execute:

```bash
docker run --rm 0123213/fullcycle-go
```

## Dockerfile

O projeto utiliza um build multi-stage e uma imagem final baseada em `scratch`, reduzindo o tamanho da imagem publicada para menos de 2 MB.

## Tecnologias

- Go
- Docker
- Docker Hub
