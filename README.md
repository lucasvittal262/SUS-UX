# Análise da experiência dos usuários do SUS no Rio de Janeiro

![Status: em desenvolvimento](https://img.shields.io/badge/Status-em%20desenvolvimento-orange)

> Este documento descreve a ideia inicial do projeto e a linha pela qual ele está sendo desenvolvido atualmente. Entretanto, a depender dos fatores a serem descobertos, o escopo, os objetivos e as soluções ainda podem mudar, mas a concepção essencial será mantida.

## Sobre o projeto

A proposta é criar uma solução analítica *self-service* que consolide a experiência dos usuários do Sistema Único de Saúde (SUS) no estado do Rio de Janeiro. O produto final será um dashboard interativo que mostre a percepção dos usuários sobre os serviços públicos de saúde e os principais motivos que influenciam essas avaliações, relacionando-os a indicadores populacionais.

## Para quem

- **Gestores públicos:** ferramentas para orientar melhorias nos serviços de saúde por unidade, bairro, município e no estado.
- **População:** transparência sobre a qualidade dos serviços, para cobrar políticos e autoridades competentes e escolher unidades com melhor atendimento.

## Navegação e filtros

A filtragem parte primeiro da **unidade territorial**:

- **Estado:** visão de todo o Rio de Janeiro.
- **Município:** visão de um município específico.
- **Bairro:** visão de um bairro dentro do município escolhido.

Após a seleção do território, o usuário poderá refinar a análise por **unidade de saúde** e **tipo de atendimento ou serviço**.

## O que o dashboard deve responder

Para o território selecionado:

1. Qual é o sentimento predominante sobre a experiência nos hospitais públicos?
2. Em quantos hospitais o sentimento positivo prevalece sobre o negativo?
3. Em quantos hospitais o sentimento negativo prevalece sobre o positivo?
4. Quais são os principais motivos das experiências ruins?
5. Quais são os principais motivos das experiências boas?
6. Quais são os valores dos indicadores populacionais relevantes?

## Indicadores populacionais

A análise incluirá indicadores populacionais, cuja seleção **ainda será definida** com base na literatura, na disponibilidade dos dados e na orientação acadêmica. Candidatos iniciais:

| Indicador | O que pode ajudar a entender |
| --- | --- |
| População residente | Tamanho da demanda potencial |
| Densidade demográfica | Concentração da população no território |
| Habitantes por unidade pública de saúde | Pressão potencial sobre a rede |
| Proporção de crianças e idosos | Perfil das necessidades de saúde |
| Rendimento e alfabetização | Vulnerabilidade social |
| Saneamento básico | Condições que afetam a saúde |

## Diagrama de arquitetura

```mermaid
flowchart LR
    subgraph fontes["Fontes de dados (online)"]
        direction TB
        cnes[("CNES")]
        censo[("Censo 2022")]
        gmaps[("Google Maps API")]
    end

    juncao(("+"))

    subgraph plataforma["Plataforma analítica"]
        direction LR
        db[("PostgreSQL<br/>estabelecimento de saúde UX")]
        dash["Dashboard<br/>(Apache Superset)"]
    end

    usuario(["👤 Usuário"])

    cnes --- juncao
    censo --- juncao
    gmaps --- juncao
    juncao --> db
    db --> dash
    dash <--> usuario
```

## Escopo

| Etapa | Abrangência |
| --- | --- |
| Primeira versão | Estado do Rio de Janeiro |
| Visão futura | Expansão para todo o Brasil |

## Fontes de dados

| Fonte | Uso previsto |
| --- | --- |
| CNES (Cadastro Nacional de Estabelecimentos de Saúde) | Identificar as unidades de saúde, seus tipos e serviços |
| Censo Demográfico 2022 (IBGE) | Fornecer indicadores populacionais dos territórios atendidos |
| Comentários do Google Maps | Analisar o sentimento e os motivos das experiências dos usuários |