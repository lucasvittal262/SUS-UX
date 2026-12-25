# Análise da experiência dos usuários do SUS no Rio de Janeiro

> **Status: em concepção.** Este documento descreve a ideia inicial do projeto. Escopo, objetivos e soluções ainda podem mudar.

## Sobre o projeto

A proposta é criar uma solução analítica que consolide a experiência dos usuários do Sistema Único de Saúde (SUS) no estado do Rio de Janeiro. O produto final imaginado é um dashboard que mostre como os usuários avaliam os serviços e o que motiva essas avaliações.

## Para quem

- **Gestores públicos:** ferramentas para orientar melhorias nos serviços de saúde por unidade, bairro e município.
- **População:** transparência sobre a qualidade dos serviços, para cobrar políticos e autoridades competentes e escolher unidades com melhor atendimento.

## O que o dashboard deve responder

1. Qual é o sentimento predominante sobre a experiência em cada hospital público, bairro e município?
2. Em quantos hospitais o sentimento positivo prevalece sobre o negativo?
3. Em quantos hospitais o sentimento negativo prevalece sobre o positivo?
4. Quais são os principais motivos das experiências ruins?
5. Quais são os principais motivos das experiências boas?

Como objetivo desejável, essas análises poderão ser filtradas por **tipo de atendimento ou serviço**, ajudando a identificar onde investir para obter melhorias.
## Diagrama arquitetura 
```mermaid
flowchart LR
    subgraph fontes["Fontes de dados (online)"]
        direction TB
        cnes[("CNES")]
        cnefe[("CNEFE")]
        gmaps[("Google Maps")]
    end

    juncao(("+"))

    subgraph plataforma["Plataforma analítica"]
        direction LR
        db[("PostgreSQL<br/>estabelecimento de saúde UX")]
        dash["Dashboard<br/>(Apache Superset)"]
    end

    usuario(["👤 Usuário"])

    cnes --- juncao
    cnefe --- juncao
    gmaps --- juncao
    juncao --> db
    db --> dash
    dash <--> usuario
```

## Escopo

| Etapa | Abrangência |
|---|---|
| Primeira versão | Estado do Rio de Janeiro |
| Visão futura | Expansão para todo o Brasil |

## Fontes de dados

| Fonte | Uso previsto |
|---|---|
| CNES (Cadastro Nacional de Estabelecimentos de Saúde) | Identificar as unidades de saúde, seus tipos e serviços |
| CNEFE (Cadastro Nacional de Endereços para Fins Estatísticos, do IBGE) | Apoiar a localização das unidades e a análise territorial |
| Comentários do Google Maps | Analisar o sentimento e os motivos das experiências dos usuários |
