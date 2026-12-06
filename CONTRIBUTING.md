# Guia de contribuição: Api-Connect

O projeto compara duas implementações independentes: uma API Node.js/Express e uma aplicação .NET com Aspire. Correções de contratos, documentação, inicialização, validação e testes são bem-vindas. Identifique sempre qual trilha a alteração afeta.

## Escolha o canal

| Situação | Canal |
| --- | --- |
| Bug comum, documentação ou proposta de melhoria | [Issues do repositório](https://github.com/RMBarros-Dev/Api-Connect/issues) |
| Mudança pronta para revisão | Pull Request com escopo e evidências |
| Suspeita de vulnerabilidade ou exposição de dados | Canal privado da [política de segurança](SECURITY.md) |
| Problema de convivência ou assédio | Canal privado do [código de conduta](CODE_OF_CONDUCT.md) |

Antes de propor uma mudança ampla, procure discussões já abertas e descreva o comportamento esperado. Crie uma branch para uma alteração por vez. Se mudar instruções de uso, confira o [README em inglês](README.md) e o [README em português](README.pt-BR.md); não edite manualmente os blocos de métricas gerados.

## Valide antes de abrir o Pull Request

Execute na raiz somente as trilhas afetadas, ou ambas se a mudança tocar documentação ou infraestrutura compartilhada. Para Node.js/Express, use Node.js 22 e npm:

```bash
npm ci
npm test
node --check server.js
```

Para Aspire, use o SDK .NET 10:

```bash
dotnet restore "Api-Connect.slnx"
dotnet build "Api-Connect.slnx" --configuration Release --no-restore
```

Para um ensaio local, siga a seção da trilha no [README em português](README.pt-BR.md). No Express, preserve métodos HTTP, campos, códigos de resposta e o comportamento de armazenamento em memória. No Aspire, descreva a configuração de serviços afetada e não atribua resultados de uma trilha à outra. Veja a [CI das duas trilhas](.github/workflows/ci.yml).

No PR, inclua motivo, escopo, comportamento observado e verificações realmente executadas. Use somente dados sintéticos e remova credenciais e informações pessoais de logs e capturas. Diga o que não foi possível verificar. Consulte os termos em [LICENSE.txt](LICENSE.txt).

## English summary

Specify the Express or Aspire track. Use Node.js 22 with npm for the Express checks, or .NET 10 to restore and build the Aspire solution. Keep both README editions consistent and preserve generated metrics. Use the [security policy](SECURITY.md) for confidential reports.
