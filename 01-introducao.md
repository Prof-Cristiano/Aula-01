# Aula 01 - Criando uma Aplicação de Console em C#

## Objetivo

Nesta aula vamos aprender como criar e executar uma aplicação de console utilizando **C#** e o **.NET SDK** através do terminal integrado do Visual Studio Code.

---

## 1º Passo: Abrir o Terminal Integrado

Primeiramente, abra o terminal integrado do Visual Studio Code.

### Procedimento:

1. Clique com o botão direito do mouse sobre a pasta do projeto:

```
Aula-01
```

2. Escolha a opção:

```
Abrir no Terminal Integrado
```

O terminal será aberto já apontando para o diretório da aula.

---

## 2º Passo: Criar um novo projeto

No terminal, execute o comando abaixo:

```bash
dotnet new console -n PrimeiroProjeto
```

### Entendendo o comando:

| Comando | Descrição |
|---|---|
| `dotnet` | Representa o SDK do .NET que será utilizado |
| `new` | Cria um novo projeto .NET |
| `console` | Define o tipo de aplicação que será criada |
| `-n PrimeiroProjeto` | Define o nome do projeto |

> **Observação:**  
> O nome do projeto não deve conter:
>
> - Acentos
> - Espaços
> - Caracteres especiais

Exemplos válidos:

```text
PrimeiroProjeto
CalculadoraConsole
SistemaCadastro
```

Exemplos inválidos:

```text
Primeiro Projeto
Primeiro-Projeto!
AplicaçãoConsole
```

---

## 3º Passo: Executar o projeto

Para executar a aplicação, é necessário estar no diretório onde está localizado o arquivo:

```text
.csproj
```

Exemplo:

```text
PrimeiroProjeto.csproj
```

No terminal, execute:

```bash
dotnet run
```

O .NET irá compilar o projeto e iniciar a aplicação no console.

---

## Estrutura criada pelo comando

Após executar:

```bash
dotnet new console -n PrimeiroProjeto
```

O .NET cria automaticamente uma estrutura semelhante a esta:

```
PrimeiroProjeto
│
├── PrimeiroProjeto.csproj
│
├── Program.cs
│
└── obj/
```

### Arquivos principais:

### Program.cs

Arquivo principal da aplicação.  
É onde escreveremos o código C#.

### PrimeiroProjeto.csproj

Arquivo de configuração do projeto .NET.

Ele contém informações como:

- Versão do framework utilizado
- Dependências
- Configurações de compilação

---

## Comandos utilizados nesta aula

### Criar um projeto Console

```bash
dotnet new console -n NomeDoProjeto
```

### Executar o projeto

```bash
dotnet run
```

---

## Conclusão

Nesta aula aprendemos:

✅ Como abrir o terminal integrado no Visual Studio Code  
✅ Como criar um projeto Console utilizando o .NET CLI  
✅ Como entender a estrutura básica de um projeto C#  
✅ Como executar uma aplicação utilizando o comando `dotnet run`

Na próxima aula iremos começar a escrever código C# dentro do arquivo `Program.cs`.