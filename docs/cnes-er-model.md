
# Modelo relacional do CNES

108 tabelas, a partir dos arquivos `*201701.csv`. Chaves e relacionamentos foram **inferidos** pelos nomes dos campos e precisam ser validados com os dados.

Prefixos: `tb` = entidades e domínios; `rl` = relacionamentos. O sufixo `201701` foi omitido.

## 1. Estabelecimento, território e classificação

```mermaid
erDiagram
    tbEstabelecimento {
        string CO_UNIDADE PK
        string CO_CNES
        string NU_CNPJ_MANTENEDORA FK
        string TP_PFPJ
        string NIVEL_DEP
        string NO_RAZAO_SOCIAL
        string NO_FANTASIA
        string NO_LOGRADOURO
        string NU_ENDERECO
        string NO_COMPLEMENTO
        string NO_BAIRRO
        string CO_CEP
        string CO_REGIAO_SAUDE
        string CO_MICRO_REGIAO
        string CO_DISTRITO_SANITARIO
        string CO_DISTRITO_ADMINISTRATIVO
        string NU_TELEFONE
        string NU_FAX
        string NO_EMAIL
        string NU_CPF
        string NU_CNPJ
        string CO_ATIVIDADE FK
        string CO_CLIENTELA FK
        string NU_ALVARA
        string DT_EXPEDICAO
        string TP_ORGAO_EXPEDIDOR
        string DT_VAL_LIC_SANI
        string TP_LIC_SANI
        string TP_UNIDADE FK
        string CO_TURNO_ATENDIMENTO FK
        string CO_ESTADO_GESTOR FK
        string CO_MUNICIPIO_GESTOR FK
        string DT_ATUALIZACAO
        string CO_USUARIO
        string CO_CPFDIRETORCLN
        string REG_DIRETORCLN
        string ST_ADESAO_FILANTROP
        string CO_MOTIVO_DESAB FK
        string NO_URL
        string NU_LATITUDE
        string NU_LONGITUDE
        string DT_ATU_GEO
        string NO_USUARIO_GEO
        string CO_NATUREZA_JUR FK
        string TP_ESTAB_SEMPRE_ABERTO
        string ST_GERACREDITO_GERENTE_SGIF
        string ST_CONEXAO_INTERNET
        string CO_TIPO_UNIDADE
        string NO_FANTASIA_ABREV
        string TP_GESTAO
        string DT_ATUALIZACAO_ORIGEM
        string CO_TIPO_ESTABELECIMENTO FK
        string CO_ATIVIDADE_PRINCIPAL FK
        string ST_CONTRATO_FORMALIZADO
        string CO_TIPO_ABRANGENCIA FK
        string ST_COWORKING
    }
    tbMantenedora {
        string NU_CNPJ_MANTENEDORA PK
        string CO_BANCO FK
        string NU_AGENCIA
        string NU_CONTA_CORRENTE
        string NO_RAZAO_SOCIAL
        string NO_LOGRADOURO
        string NU_ENDERECO
        string NO_COMPLEMENTO
        string NO_BAIRRO
        string CO_CEP
        string CO_MUNICIPIO FK
        string CO_REGIAO_SAUDE
        string NU_TELEFONE
        string DT_PREENCHIMENTO
        string ST_FMS_FES
        string NU_CNPJ_FMS_FES
        string CO_NATUREZA_JUR FK
        string DT_ATUALIZACAO
        string CO_USUARIO
        string CO_GESTOR
        string CO_MUNICIPIO_MANT
        string DT_ATUALIZACAO_ORIGEM
    }
    tbMunicipio {
        string CO_MUNICIPIO PK
        string NO_MUNICIPIO
        string CO_SIGLA_ESTADO FK
        string TP_CADASTRO
        string TP_PACTO
        string TP_ENVIA
        string TP_ENVIA_CNES
        string TP_CIB_SAS
        string TP_PLENO_ORIGEM
        string TP_MAC
        string NU_POPULACAO
        string NU_DENSIDADE
        string CMTP_INICIO_MAC
    }
    tbEstado {
        string CO_UF PK
        string CO_SIGLA
        string NO_DESCRICAO
    }
    tbNaturezaJuridica {
        string CO_NATUREZA_JUR PK
        string DS_NATUREZA_JUR
    }
    tbBanco {
        string CO_BANCO PK
        string DS_BANCO
    }
    tbTipoUnidade {
        string CO_TIPO_UNIDADE PK
        string DS_TIPO_UNIDADE
    }
    tbSubTipo {
        string CO_TIPO_UNIDADE PK, FK
        string CO_SUB_TIPO PK
        string DS_SUB_TIPO
    }
    rlEstabSubTipo {
        string CO_UNIDADE FK
        string CO_TIPO_UNIDADE FK
        string CO_SUB_TIPO_UNIDADE FK
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbTipoEstabelecimento {
        string CO_TIPO_ESTABELECIMENTO PK
        string DS_TIPO_ESTABELECIMENTO
        string DS_CONCEITO_TIPO
    }
    tbAtividade {
        string CO_GRUPO_ATIVIDADE FK
        string CO_ATIVIDADE PK
        string DS_ATIVIDADE
        string DS_CONCEITO_ATIVIDADE
    }
    tbGrupoAtividade {
        string CO_GRUPO_ATIVIDADE PK
        string DS_GRUPO_ATIVIDADE
    }
    rlAtividadeObrigatoria {
        string CO_TIPO_ESTABELECIMENTO FK
        string CO_ATIVIDADE_OBRIGATORIA FK
    }
    rlTipoEstabAtividade {
        string CO_TIPO_ESTABELECIMENTO FK
        string CO_ATIVIDADE FK
    }
    tbEstabAtivSecundaria {
        string CO_UNIDADE FK
        string CO_ATIVIDADE_SECUNDARIA FK
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbAtividadeEnsino {
        string CO_ATIVIDADE PK
        string DS_ATIVIDADE
    }
    tbFluxoDadosClientela {
        string CO_CLIENTELA PK
        string DS_CLIENTELA
    }
    tbTurnoAtendimento {
        string CO_TURNO_ATENDIMENTO PK
        string DS_TURNO_ATENDIMENTO
    }
    tbEstabHorarioAtend {
        string CO_UNIDADE FK
        string CO_DIA_SEMANA
        string HR_INICIO_ATENDIMENTO
        string HR_FIM_ATENDIMENTO
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbMotivoDesativacao {
        string CD_MOTIVO_DESAB PK
        string DS_MOTIVO_DESAB
    }
    tbTipoAbrangencia {
        string CO_TIPO_ABRANGENCIA PK
        string DS_ABRANGENCIA
    }
    rlEstabEndCompl {
        string CO_UNIDADE PK, FK
        string CO_END_COMPL PK
        string NO_IDENTIFICACAO
        string TP_LOGR
        string NO_LOGRADOURO
        string NU_ENDERECO
        string NO_COMPLEMENTO
        string NO_BAIRRO
        string CO_CEP
        string CO_MUNICIPIO
        string NO_DDD_TEL
        string NU_TELEFONE
        string NO_DDD_FAX
        string NU_FAX
        string NO_EMAIL
        string DT_ATIVACAO
        string DT_DESATIVACAO
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlEstabRepresentante {
        string CO_UNIDADE FK
        string CO_CPF
        string NO_REPRESENTANTE
        string DS_CARGO
        string DS_E_MAIL
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlAdmGerenciaCnes {
        string NU_CNPJ_ADM
        string CO_UNIDADE FK
        string DT_VIGENCIA_INICIAL
        string DT_VIGENCIA_FINAL
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbEstabContrato {
        string CO_UNIDADE FK
        string SEQ_CONTRATO
        string NO_REFERENCIA
        string CO_TIPO_CONTR
        string TP_GESTAO_CONTR
        string NU_DOC_PORTARIA
        string DT_VIGENCIA_INICIAL
        string DT_VIGENCIA_FINAL
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlEstabOrgParc {
        string CO_UNIDADE FK
        string CO_ORG_PARCEIRA
        string NO_ORG_PARCEIRA
        string NU_CNPJ
        string CO_CNES
        string CO_TIPO_LOGRADOURO
        string NO_LOGRADOURO
        string NU_NUMERO
        string NO_COMPLEMENTO
        string NO_BAIRRO
        string CO_CEP
        string CO_MUNICIPIO_END
        string NU_DDD_TEL
        string NU_TELEFONE
        string NU_DDD_FAX
        string NU_FAX
        string NO_URL
        string NO_E_MAIL
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlCooperativa {
        string CO_UNIDADE FK
        string CO_COOPERATIVA
        string CO_CBO FK
        string CO_USUARIO
        string DT_ATUALIZACAO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlEstabProgFundo {
        string CO_UNIDADE FK
        string CO_ATIVIDADE
        string TP_ESTADUAL_MUNICIPAL
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbIncentivos {
        string CO_MUNICIPIO FK
        string TP_INCENTIVO
        string CO_INCENTIVO
        string DT_PORTARIA
        string NU_PORTARIA
        string CMTP_INICIO
        string CMTP_FIM
        string DT_INCLUSAO
        string DT_HORA_INCLUSAO
        string NU_CPF
        string CO_GESTOR
        string TP_OPERACAO
    }
    rlEstabTeleCnes {
        string CO_UNIDADE FK
        string CO_CNES
        string NO_FANTASIA
        string CO_MUNICIPIO
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbEstabelecimento ||--o{ rlAdmGerenciaCnes : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlCooperativa : "CO_UNIDADE"
    tbAtividadeProfissional ||--o{ rlCooperativa : "CO_CBO"
    tbEstabelecimento ||--o{ rlEstabEndCompl : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabOrgParc : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabProgFundo : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabRepresentante : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabSubTipo : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabTeleCnes : "CO_UNIDADE"
    tbEstabelecimento ||--o{ tbEstabAtivSecundaria : "CO_UNIDADE"
    tbEstabelecimento ||--o{ tbEstabContrato : "CO_UNIDADE"
    tbEstabelecimento ||--o{ tbEstabHorarioAtend : "CO_UNIDADE"
    tbMantenedora ||--o{ tbEstabelecimento : "NU_CNPJ_MANTENEDORA"
    tbNaturezaJuridica ||--o{ tbEstabelecimento : "CO_NATUREZA_JUR"
    tbTipoUnidade ||--o{ tbEstabelecimento : "TP_UNIDADE"
    tbTipoEstabelecimento ||--o{ tbEstabelecimento : "CO_TIPO_ESTABELECIMENTO"
    tbAtividade ||--o{ tbEstabelecimento : "CO_ATIVIDADE_PRINCIPAL"
    tbAtividadeEnsino ||--o{ tbEstabelecimento : "CO_ATIVIDADE"
    tbFluxoDadosClientela ||--o{ tbEstabelecimento : "CO_CLIENTELA"
    tbTurnoAtendimento ||--o{ tbEstabelecimento : "CO_TURNO_ATENDIMENTO"
    tbMotivoDesativacao ||--o{ tbEstabelecimento : "CO_MOTIVO_DESAB"
    tbTipoAbrangencia ||--o{ tbEstabelecimento : "CO_TIPO_ABRANGENCIA"
    tbMunicipio ||--o{ tbEstabelecimento : "CO_MUNICIPIO_GESTOR"
    tbEstado ||--o{ tbEstabelecimento : "CO_ESTADO_GESTOR"
    tbEstado ||--o{ tbMunicipio : "CO_SIGLA_ESTADO"
    tbBanco ||--o{ tbMantenedora : "CO_BANCO"
    tbNaturezaJuridica ||--o{ tbMantenedora : "CO_NATUREZA_JUR"
    tbMunicipio ||--o{ tbMantenedora : "CO_MUNICIPIO"
    tbTipoUnidade ||--o{ tbSubTipo : "CO_TIPO_UNIDADE"
    tbSubTipo ||--o{ rlEstabSubTipo : "CO_TIPO_UNIDADE, CO_SUB_TIPO_UNIDADE"
    tbGrupoAtividade ||--o{ tbAtividade : "CO_GRUPO_ATIVIDADE"
    tbTipoEstabelecimento ||--o{ rlAtividadeObrigatoria : "CO_TIPO_ESTABELECIMENTO"
    tbAtividade ||--o{ rlAtividadeObrigatoria : "CO_ATIVIDADE_OBRIGATORIA"
    tbTipoEstabelecimento ||--o{ rlTipoEstabAtividade : "CO_TIPO_ESTABELECIMENTO"
    tbAtividade ||--o{ rlTipoEstabAtividade : "CO_ATIVIDADE"
    tbAtividade ||--o{ tbEstabAtivSecundaria : "CO_ATIVIDADE_SECUNDARIA"
    tbMunicipio ||--o{ tbIncentivos : "CO_MUNICIPIO"
```

## 2. Serviços, atendimento e habilitações

```mermaid
erDiagram
    tbServicoEspecializado {
        string CO_SERVICO_ESPECIALIZADO PK
        string DS_SERVICO_ESPECIALIZADO
    }
    tbClassificacaoServico {
        string CO_CLASSIFICACAO_SERVICO PK
        string CO_SERVICO_ESPECIALIZADO PK, FK
        string DS_CLASSIFICACAO_SERVICO
    }
    rlEstabServClass {
        string CO_UNIDADE PK, FK
        string CO_SERVICO PK, FK
        string CO_CLASSIFICACAO PK, FK
        string TP_CARACTERISTICA
        string CO_CNPJCPF
        string CO_AMBULATORIAL
        string CO_AMBULATORIAL_SUS
        string CO_HOSPITALAR
        string CO_HOSPITALAR_SUS
        string CO_END_COMPL FK
        string ST_ATIVO_SN
        string DT_ATUALIZACAO
        string CO_USUARIO
    }
    tbServicoApoio {
        string CO_SERVICO_APOIO PK
        string DS_SERVICO_APOIO
    }
    rlEstabServicoApoio {
        string CO_UNIDADE FK
        string CO_SERVICO_APOIO FK
        string CO_CARACTERISTICA
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbAtendimentoPrestado {
        string CO_ATENDIMENTO_PRESTADO PK
        string DS_ATENDIMENTO_PRESTADO
    }
    tbConvenio {
        string CO_CONVENIO PK
        string DS_CONVENIO
    }
    rlEstabAtendPrestConv {
        string CO_UNIDADE FK
        string CO_ATENDIMENTO_PRESTADO FK
        string CO_CONVENIO FK
        string CO_USUARIO
        string DT_ATUALIZACAO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbServicoReferenciado {
        string CO_UNIDADE FK
        string CO_SERVICO_REFERENCIADO FK
        string TP_SERVICO_REFERENCIADO FK
        string CO_CNPJ
        string NO_RAZAO_SOCIAL
        string CO_MUNICIPIO FK
        string CO_USUARIO
        string DT_ATUALIZACAO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbTipoServicoReferenciado {
        string CO_TIPO_SERVICO_REFERENCIADO PK
        string TP_TIPO_SERVICO_REFERENCIADO PK
        string DS_TIPO_SERVICO_REFERENCIADO
    }
    tbSubGruposHabilitacao {
        string CO_CODIGO_GRUPO PK
        string NO_DESCRICAO_GRUPO
        string TP_ORIGEM
        string TP_HABILITACAO
    }
    rlEstabSipac {
        string CO_UNIDADE FK
        string COD_SUB_GRUPO_HABILITACAO FK
        string CMTP_INICIO
        string CMTP_FIM
        string NU_LEITOS
        string NO_PORTARIA
        string DT_ATUALIZACAO
        string CO_USUARIO
        string TP_HABILITACAO
    }
    rlEstabCentralReg {
        string CO_UNIDADE PK, FK
        string CO_SEQ_CENTRAL PK
        string NO_CENTRAL
        string CO_SUBTIPO_CENTRAL
        string CO_TIPO_LOGRADOURO
        string NO_LOGRADOURO
        string NU_NUMERO
        string NO_COMPLEMENTO
        string NO_BAIRRO
        string CO_CEP
        string CO_MUNICIPIO_END
        string NU_DDD_TEL
        string NU_TELEFONE
        string NU_DDD_FAX
        string NU_FAX
        string NO_URL
        string NO_E_MAIL
        string DT_ATIVACAO
        string DT_DESATIVACAO
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlEstabSamu {
        string CO_UNIDADE FK
        string DT_ATIVACAO
        string CO_UNIDADE_CENTRAL FK
        string CO_SEQ_CENTRAL FK
        string CO_PLACA
        string NU_CHASSI
        string CO_PREFIXO_AERONAVE
        string NU_EMBARCA_MARINHA
        string DT_DESATIVACAO
        string CO_DESATIVACAO
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlEstabAtenPsico {
        string CO_UNIDADE FK
        string TP_ESTRUTURA
        string ST_PARCERIA_ONG
        string NU_CNPJ_ONG
        string NU_VAGAS_ACOL_NOTUR
        string CO_PROFISSIONAL_SUS FK
        string CO_CBO FK
        string TP_SUS_NAO_SUS
        string IND_VINCULACAO
        string CO_CNES_REFERENCIA
        string ST_UNIDADE_REGIONAL
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlMunAtenPsico {
        string CO_UNIDADE FK
        string CO_MUNICIPIO FK
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlEstabUnidAcolhim {
        string CO_UNIDADE PK, FK
        string SQ_ACOLHIMENTO PK
        string NO_ACOLHIMENTO
        string NU_ACOLHIMENTO
        string TP_ACOLHIMENTO
        string NO_LOGRADOURO
        string DS_COMPLEMENTO
        string NU_LOGRADOURO
        string NO_BAIRRO
        string CO_MUNICIPIO
        string CO_CEP
        string CO_DDD
        string NU_TELEFONE
        string TP_ESTRUTURA
        string ST_PARCERIA_ONG
        string NU_CNPJ_ONG
        string NU_VAGAS
        string CO_PROFISSIONAL_SUS FK
        string CO_CBO FK
        string TP_SUS_NAO_SUS
        string IND_VINCULACAO
        string DT_ATIVACAO
        string DT_DESATIVACAO
        string CO_CNES_REFERENCIA
        string ST_UNIDADE_REGIONAL
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlMunUnidAcolhim {
        string CO_UNIDADE FK
        string SQ_ACOLHIMENTO FK
        string CO_MUNICIPIO FK
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlEstabRegimeRes {
        string CO_UNIDADE FK
        string TP_MODULO
        string NU_VAGAS_EXISTENTES
        string NU_VAGAS_SUS
        string DT_ATIVACAO
        string DT_DESATIVACAO
        string CO_PROFISSIONAL_SUS FK
        string CO_CBO FK
        string TP_SUS_NAO_SUS
        string IND_VINCULACAO
        string CO_CNES_CAPS_REF
        string CO_PROF_SUS_CAPS_REF
        string CO_CBO_CAPS_REF
        string TP_SUS_NAO_SUS_CAPS_REF
        string IND_VINCULACAO_CAPS_REF
        string CO_CNES_UNID_BASICA_REF
        string CO_CNES_HOSP_GERAL_REF
        string ST_UNIDADE_REGIONAL
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlMunRegimeRes {
        string CO_UNIDADE FK
        string CO_MUNICIPIO FK
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbResidenciaMed {
        string CO_UNIDADE PK, FK
        string SQ_RESIDENCIA PK
        string NU_RESIDENCIA
        string NO_REFERENCIA
        string NO_LOGRADOURO
        string DS_COMPLEMENTO
        string NU_LOGRADOURO
        string NO_BAIRRO
        string CO_MUNICIPIO
        string CO_CEP
        string CO_DDD
        string NU_TELEFONE
        string TP_SRT
        string NU_CUIDADORES
        string NU_CAPACIDADE_MASC
        string NU_CAPACIDADE_FEM
        string CO_PROFISSIONAL_SUS FK
        string CO_CBO FK
        string TP_SUS_NAO_SUS
        string IND_VINCULACAO
        string DT_ATIVACAO
        string DT_DESATIVACAO
        string ST_PARCERIA_ONG
        string NU_CNPJ_ONG
        string DT_ATUALIZACAO
        string NO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbProfResidencia {
        string CO_UNIDADE FK
        string NU_RESIDENCIA
        string CO_PROFISSIONAL_SUS FK
        string CO_CBO FK
        string IND_VINCULACAO
        string TP_SUS_NAO_SUS
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbEstabelecimento ||--o{ rlEstabAtendPrestConv : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabAtenPsico : "CO_UNIDADE"
    tbDadosProfissionalSus ||--o{ rlEstabAtenPsico : "CO_PROFISSIONAL_SUS"
    tbAtividadeProfissional ||--o{ rlEstabAtenPsico : "CO_CBO"
    tbEstabelecimento ||--o{ rlEstabCentralReg : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabRegimeRes : "CO_UNIDADE"
    tbDadosProfissionalSus ||--o{ rlEstabRegimeRes : "CO_PROFISSIONAL_SUS"
    tbAtividadeProfissional ||--o{ rlEstabRegimeRes : "CO_CBO"
    tbEstabelecimento ||--o{ rlEstabSamu : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabServClass : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabServicoApoio : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabSipac : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabUnidAcolhim : "CO_UNIDADE"
    tbDadosProfissionalSus ||--o{ rlEstabUnidAcolhim : "CO_PROFISSIONAL_SUS"
    tbAtividadeProfissional ||--o{ rlEstabUnidAcolhim : "CO_CBO"
    tbEstabelecimento ||--o{ rlMunAtenPsico : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlMunRegimeRes : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlMunUnidAcolhim : "CO_UNIDADE"
    tbEstabelecimento ||--o{ tbProfResidencia : "CO_UNIDADE"
    tbDadosProfissionalSus ||--o{ tbProfResidencia : "CO_PROFISSIONAL_SUS"
    tbAtividadeProfissional ||--o{ tbProfResidencia : "CO_CBO"
    tbEstabelecimento ||--o{ tbResidenciaMed : "CO_UNIDADE"
    tbDadosProfissionalSus ||--o{ tbResidenciaMed : "CO_PROFISSIONAL_SUS"
    tbAtividadeProfissional ||--o{ tbResidenciaMed : "CO_CBO"
    tbEstabelecimento ||--o{ tbServicoReferenciado : "CO_UNIDADE"
    tbServicoEspecializado ||--o{ tbClassificacaoServico : "CO_SERVICO_ESPECIALIZADO"
    tbClassificacaoServico ||--o{ rlEstabServClass : "CO_SERVICO, CO_CLASSIFICACAO"
    rlEstabEndCompl ||--o{ rlEstabServClass : "CO_UNIDADE, CO_END_COMPL"
    tbServicoApoio ||--o{ rlEstabServicoApoio : "CO_SERVICO_APOIO"
    tbAtendimentoPrestado ||--o{ rlEstabAtendPrestConv : "CO_ATENDIMENTO_PRESTADO"
    tbConvenio ||--o{ rlEstabAtendPrestConv : "CO_CONVENIO"
    tbSubGruposHabilitacao ||--o{ rlEstabSipac : "COD_SUB_GRUPO_HABILITACAO"
    tbTipoServicoReferenciado ||--o{ tbServicoReferenciado : "CO_SERVICO_REFERENCIADO, TP_SERVICO_REFERENCIADO"
    tbMunicipio ||--o{ tbServicoReferenciado : "CO_MUNICIPIO"
    rlEstabCentralReg ||--o{ rlEstabSamu : "CO_UNIDADE_CENTRAL, CO_SEQ_CENTRAL"
    rlEstabUnidAcolhim ||--o{ rlMunUnidAcolhim : "CO_UNIDADE, SQ_ACOLHIMENTO"
    tbMunicipio ||--o{ rlMunUnidAcolhim : "CO_MUNICIPIO"
    tbMunicipio ||--o{ rlMunAtenPsico : "CO_MUNICIPIO"
    tbMunicipio ||--o{ rlMunRegimeRes : "CO_MUNICIPIO"
```

## 3. Estrutura física, equipamentos e qualidade

```mermaid
erDiagram
    tbLeito {
        string CO_LEITO PK
        string DS_LEITO
        string TP_LEITO
    }
    rlEstabComplementar {
        string CO_UNIDADE FK
        string CO_LEITO FK
        string CO_TIPO_LEITO
        string TP_ALTACOMP
        string QT_EXIST
        string QT_CONTR
        string QT_SUS
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbEquipamento {
        string CO_EQUIPAMENTO PK
        string CO_TIPO_EQUIPAMENTO PK, FK
        string DS_EQUIPAMENTO
    }
    tbTipoEquipamento {
        string CO_TIPO_EQUIPAMENTO PK
        string DS_TIPO_EQUIPAMENTO
    }
    rlEstabEquipamento {
        string CO_UNIDADE FK
        string CO_EQUIPAMENTO FK
        string CO_TIPO_EQUIPAMENTO FK
        string QT_EXISTENTE
        string QT_USO
        string TP_SUS
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbInstalFisicaParaAssist {
        string CO_INSTALACAO PK
        string CO_SUBTIPO_INSTALACAO FK
        string DS_INSTALACAO
        string TP_INSTALACAO FK
    }
    tbSubtipoInstalacao {
        string CO_SUBTIPO_INSTALACAO PK
        string DS_SUBTIPO_INSTALACAO
    }
    tbTipoInstalacaoFisica {
        string CO_TIPO_INSTALACAO_FISICA PK
        string DS_TIPO_INSTALACAO_FISICA
    }
    rlEstabInstFisiAssist {
        string CO_UNIDADE FK
        string CO_INSTALACAO FK
        string QT_INSTALACAO
        string NU_LEITOS
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbAvaliacao {
        string CO_AVALIACAO PK
        string DS_AVALIACAO
    }
    tbClassificacaoAval {
        string CO_AVALIACAO PK, FK
        string CO_CLASSIFICACAO PK
        string DS_CLASSIFICACAO
    }
    tbInstituicaoAvaliadora {
        string CO_INSTITUICAO_AVALIADORA PK
        string DS_INSTITUICAO_AVALIADORA
    }
    rlEstabAvaliacao {
        string CO_UNIDADE FK
        string CO_AVALIACAO FK
        string CO_CLASSIFICACAO FK
        string DT_AVALIACAO
        string CO_INSTITUICAO_AVALIADORA FK
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbComissaoOutro {
        string CO_COMISSAO PK
        string DS_COMISSAO
    }
    rlEstabComissaoOutro {
        string CO_UNIDADE FK
        string CO_COMISSAO FK
        string DT_ATIVACAO
        string DT_DESATIVACAO
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlEstabProfComissao {
        string CO_UNIDADE FK
        string CO_COMISSAO FK
        string CO_PROFISSIONAL_SUS FK
        string CO_CBO FK
        string TP_SUS_NAO_SUS
        string TP_VINCULACAO
        string ST_RESP_TECNICO
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbColetaSeletivaRejeito {
        string CO_COLETA_REJEITO PK
        string DS_COLETA_REJEITO
    }
    rlEstabColetaSelRejeito {
        string CO_UNIDADE FK
        string CO_COLETA_REJEITO FK
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbDialise {
        string CO_UNIDADE FK
        string QT_SALA_HBSAG_POS
        string QT_SALA_HBSAG_NEG
        string QT_SALA_DPI
        string QT_SALA_DPAC
        string QT_SALA_REAG_POS
        string QT_SALA_REAG_NEG
        string QT_SALA_REHCV
        string NU_MAQH_PROP
        string NU_MAQH_OUTR
        string CO_NEFRO_RESPONSAVEL
        string CO_CPF_NEFRO
        string CO_CPF_DIRETOR
        string NO_DIRETOR_RESPONSAVEL
        string TP_FILTRO_AREIA
        string TP_FILTRO_CARVAO
        string TP_ABRANDADOR
        string TP_DEOINIZADOR
        string TP_OSMOSE_REVERSA
        string TP_OUTROS_TRAT_AGUA
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbHemoterapia {
        string CO_UNIDADE FK
        string NU_SRECEPCAD
        string NU_STRIAGHMT
        string NU_STRIAGCLN
        string NU_SCOLETA
        string NU_SAFERESE
        string NU_SPRESTOQ
        string NU_SPROCES
        string NU_SESTOQUE
        string NU_SDISTRIB
        string NU_SOROLOGIA
        string NU_SIMUNOHEM
        string NU_SPRETRANF
        string NU_SHEMOSTAS
        string NU_SCONTROLQ
        string NU_SBIOMOLEC
        string NU_SIMUNFEN
        string NU_STRANSFUS
        string NU_SSGDOADOR
        string QT_ECADRECLI
        string QT_ECENTREFR
        string QT_ERFGUASNG
        string QT_ECONGRAPD
        string QT_EEXTAPLSM
        string QT_EFREEZ18
        string QT_EFREEZ30
        string QT_EAGITPLQT
        string QT_ESELADORA
        string QT_EIRRADHEM
        string QT_EAGLTNOSC
        string QT_EMAQAFRES
        string QT_ERFGAREAG
        string QT_ERFGAMSTS
        string QT_ECAPFLLAM
        string NO_RHEMOT
        string NO_RHEMAT
        string NO_RETECSO
        string NO_MRCAPAC
        string CO_CPFMRHEMOT
        string CO_CPFMRHEMAT
        string CO_CPFMRTECSO
        string CO_CPFMCAPAC
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbQuimioRadio {
        string CO_UNIDADE FK
        string NU_SALARSIMU
        string NU_SALARPLAN
        string CO_CPFMEDRADM
        string CO_CPFMRONCPD
        string CO_CPFMRCIRON
        string CO_CPFMR_RAD
        string CO_CPFMR_FIS
        string NU_SLARARMFO
        string NU_SLARCONFM
        string NU_SLARMOLDE
        string NU_SLARBOLCP
        string NU_SLAQARMAZ
        string NU_SLAQPREPA
        string NU_SLAQCDURA
        string NU_SLAQLDURA
        string NU_SLACPFLUL
        string QT_EQRSIMULA
        string QT_EQRACELL6
        string QT_EQR_6SEME
        string QT_EQR_6COME
        string QT_RORTV1050
        string QT_RORV50150
        string QT_ROV150500
        string QT_RUNIDCOBA
        string QT_EQRBRBAIX
        string QT_EQRBRMEDI
        string QT_EQRBRALTA
        string QT_EQRMONITA
        string QT_EQRMONITI
        string QT_EQRSISPLN
        string QT_EQRDOSCLI
        string QT_EQRFONSEL
        string NO_MEDRADM
        string NO_MRONCPD
        string NO_MRCIRON
        string NO_MR_RAD
        string NO_MRFIS
        string CO_CPFMRONC
        string NO_MRONC
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbEstabelecimento ||--o{ rlEstabAvaliacao : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabColetaSelRejeito : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabComissaoOutro : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabComplementar : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabEquipamento : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabInstFisiAssist : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlEstabProfComissao : "CO_UNIDADE"
    tbDadosProfissionalSus ||--o{ rlEstabProfComissao : "CO_PROFISSIONAL_SUS"
    tbAtividadeProfissional ||--o{ rlEstabProfComissao : "CO_CBO"
    tbEstabelecimento ||--o{ tbDialise : "CO_UNIDADE"
    tbEstabelecimento ||--o{ tbHemoterapia : "CO_UNIDADE"
    tbEstabelecimento ||--o{ tbQuimioRadio : "CO_UNIDADE"
    tbLeito ||--o{ rlEstabComplementar : "CO_LEITO"
    tbEquipamento ||--o{ rlEstabEquipamento : "CO_EQUIPAMENTO, CO_TIPO_EQUIPAMENTO"
    tbTipoEquipamento ||--o{ tbEquipamento : "CO_TIPO_EQUIPAMENTO"
    tbInstalFisicaParaAssist ||--o{ rlEstabInstFisiAssist : "CO_INSTALACAO"
    tbSubtipoInstalacao ||--o{ tbInstalFisicaParaAssist : "CO_SUBTIPO_INSTALACAO"
    tbTipoInstalacaoFisica ||--o{ tbInstalFisicaParaAssist : "TP_INSTALACAO"
    tbClassificacaoAval ||--o{ rlEstabAvaliacao : "CO_AVALIACAO, CO_CLASSIFICACAO"
    tbAvaliacao ||--o{ tbClassificacaoAval : "CO_AVALIACAO"
    tbInstituicaoAvaliadora ||--o{ rlEstabAvaliacao : "CO_INSTITUICAO_AVALIADORA"
    tbComissaoOutro ||--o{ rlEstabComissaoOutro : "CO_COMISSAO"
    tbComissaoOutro ||--o{ rlEstabProfComissao : "CO_COMISSAO"
    tbColetaSeletivaRejeito ||--o{ rlEstabColetaSelRejeito : "CO_COLETA_REJEITO"
```

## 4. Profissionais e vínculos

```mermaid
erDiagram
    tbDadosProfissionalSus {
        string CO_PROFISSIONAL_SUS PK
        string CO_CPF
        string NO_PROFISSIONAL
        string CO_CNS
        string DT_ATUALIZACAO
        string CO_USUARIO
        string ST_NMPROF_CADSUS
        string CO_NACIONALIDADE
        string CO_SEQ_INCLUSAO
        string DT_ATUALIZACAO_ORIGEM
        string NO_SOCIAL
    }
    tbAtividadeProfissional {
        string CO_CBO PK
        string DS_ATIVIDADE_PROFISSIONAL
        string TP_CLASSIFICACAO_PROFISSIONAL
        string TP_CBO_SAUDE
        string ST_CBO_REGULAMENTADO
        string NO_ANO_CMPT
    }
    tbCargaHorariaSus {
        string CO_UNIDADE PK, FK
        string CO_PROFISSIONAL_SUS PK, FK
        string CO_CBO PK, FK
        string TP_SUS_NAO_SUS PK
        string IND_VINCULACAO PK
        string TP_TERCEIRO_SIH
        string QT_CARGA_HORARIA_AMBULATORIAL
        string CO_CONSELHO_CLASSE FK
        string NU_REGISTRO
        string SG_UF_CRM
        string TP_PRECEPTOR
        string TP_RESIDENTE
        string NU_CNPJ_DETALHAMENTO_VINCULO
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
        string QT_CARGA_HORARIA_OUTROS
        string QT_CARGA_HOR_HOSP_SUS
    }
    tbConselhoClasse {
        string CO_CONSELHO_CLASSE PK
        string DS_CONSELHO_CLASSE
    }
    tbModVinculo {
        string CD_VINCULACAO PK
        string DS_VINCULACAO
    }
    tbTpModVinculo {
        string CD_VINCULACAO PK, FK
        string TP_VINCULO PK
        string DS_VINCULO
    }
    tbSubTpModVinculo {
        string CD_VINCULACAO PK, FK
        string TP_VINCULO PK, FK
        string TP_SUBVINCULO PK
        string DS_SUBVINCULO
        string TP_CATEGORIA
        string DS_CONCEITO
    }
    tbOrgaoEmissor {
        string CO_ORGAO_EMISSOR
        string DS_ORGAO_EMISSOR
    }
    tbTipoEscolaridade {
        string CO_ESCOLARIDADE
        string DS_ESCOLARIDADE
    }
    tbTipoCertidao {
        string CO_TIPO_CERTIDAO
        string DS_TIPO_CERTIDAO
    }
    tbEtnia {
        string CO_ETNIA
        string DS_ETNIA
    }
    tbGestao {
        string CO_GESTAO
        string DS_GESTAO
        string TP_PROG
    }
    tbAtributo {
        string CO_INDICADOR
        string CO_ATRIBUTO
        string DS_ATRIBUTO
    }
    tbEstabelecimento ||--o{ tbCargaHorariaSus : "CO_UNIDADE"
    tbDadosProfissionalSus ||--o{ tbCargaHorariaSus : "CO_PROFISSIONAL_SUS"
    tbAtividadeProfissional ||--o{ tbCargaHorariaSus : "CO_CBO"
    tbConselhoClasse ||--o{ tbCargaHorariaSus : "CO_CONSELHO_CLASSE"
    tbModVinculo ||--o{ tbTpModVinculo : "CD_VINCULACAO"
    tbTpModVinculo ||--o{ tbSubTpModVinculo : "CD_VINCULACAO, TP_VINCULO"
```

## 5. Equipes e saúde indígena

```mermaid
erDiagram
    tbEquipe {
        string CO_MUNICIPIO PK, FK
        string CO_AREA PK, FK
        string SEQ_EQUIPE PK
        string CO_UNIDADE FK
        string TP_EQUIPE FK
        string CO_SUB_TIPO_EQUIPE FK
        string NO_REFERENCIA
        string DT_ATIVACAO
        string DT_DESATIVACAO
        string TP_POP_ASSIST_QUILOMB
        string TP_POP_ASSIST_ASSENT
        string TP_POP_ASSIST_GERAL
        string TP_POP_ASSIST_ESCOLA
        string TP_POP_ASSIST_PRONASCI
        string TP_POP_ASSIST_INDIGENA
        string TP_POP_ASSIST_RIBEIRINHA
        string TP_POP_ASSIST_SITUACAO_RUA
        string TP_POP_ASSIST_PRIV_LIBERDADE
        string TP_POP_ASSIST_CONFLITO_LEI
        string TP_POP_ASSIST_ADOL_CONF_LEI
        string CO_CNES_UOM
        string NU_CH_AMB_UOM
        string CD_MOTIVO_DESATIV FK
        string CD_TP_DESATIV
        string CO_PROF_SUS_PRECEPTOR
        string CO_CNES_PRECEPTOR
        string CO_EQUIPE
        string DT_ATUALIZACAO
        string NO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbTipoEquipe {
        string TP_EQUIPE PK
        string DS_EQUIPE
        string CO_GRUPO_EQUIPE FK
    }
    tbGrupoEquipe {
        string CO_GRUPO_EQUIPE PK
        string NO_GRUPO_EQUIPE
    }
    tbSubTipoEquipe {
        string CO_SUB_TIPO_EQUIPE PK
        string DS_SUB_TIPO_EQUIPE
    }
    tbTipoEqSubTipo {
        string TP_EQUIPE PK, FK
        string CO_SUB_TIPO_EQUIPE PK, FK
    }
    tbMotivoDesativEquipe {
        string CO_MOTIVO_DESATIV PK
        string DS_MOTIVO_DESATIV
    }
    tbArea {
        string CO_MUNICIPIO PK, FK
        string CO_AREA PK
        string DS_AREA
        string CD_SEGMENTO FK
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbSegmento {
        string CO_MUNICIPIO PK, FK
        string CO_SEGMENTO PK
        string DS_SEGMENTO
        string TP_SEGMENTO
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlEstabEquipeProf {
        string CO_MUNICIPIO FK
        string CO_AREA FK
        string SEQ_EQUIPE FK
        string CO_PROFISSIONAL_SUS FK
        string CO_UNIDADE FK
        string CO_CBO FK
        string TP_SUS_NAO_SUS
        string IND_VINCULACAO
        string CO_MICROAREA
        string DT_ENTRADA
        string DT_DESLIGAMENTO
        string CO_CNES_OUTRAEQUIPE
        string CO_MUNICIPIO_OUTRAEQUIPE
        string CO_AREA_OUTRAEQUIPE
        string CO_PROFISSIONAL_SUS_COMPL
        string CO_CBO_CH_COMPL
        string ST_EQUIPEMINIMA
        string CO_MUN_ATUACAO
        string DT_ATUALIZACAO
        string NO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlEstabEquipeMun {
        string CO_MUNICIPIO FK
        string CO_AREA FK
        string SEQ_EQUIPE FK
        string CO_MUNICIPIO_ATEND
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlEstabEqpEmbarcacao {
        string CO_MUNICIPIO FK
        string CO_AREA FK
        string SEQ_EQUIPE FK
        string NU_EMBARCACAO
        string NO_EMBARCACAO
        string DS_COMUNIDADE_ATENDIDA
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlEstabEqpUnidApoio {
        string CO_MUNICIPIO FK
        string CO_AREA FK
        string SEQ_EQUIPE FK
        string CO_ENDERECO_COMPLEMENTAR
        string CO_UNIDADE FK
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlEquipeNasfEsf {
        string CO_MUNICIPIO FK
        string CO_AREA FK
        string SEQ_EQUIPE FK
        string CO_MUNICIPIO_ESF
        string CO_AREA_ESF
        string SEQ_EQUIPE_ESF
        string NU_SEQUENCIAL
        string CO_UNIDADE FK
        string TP_EQUIPE_ESF
        string CO_CNES_ESF
        string NO_FANTASIA_ESF
        string CO_SEGMENTO_ESF
        string DS_SEGMENTO_ESF
        string DS_AREA_ESF
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlNasfEsf {
        string CO_MUNICIPIO FK
        string CO_AREA FK
        string SEQ_EQUIPE FK
        string CO_CNES
        string CO_UNIDADE FK
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbEquipeAtendCompl {
        string CO_MUNICIPIO FK
        string CO_AREA FK
        string SEQ_EQUIPE FK
        string CO_PROFISSIONAL_SUS FK
        string CO_CNES_ATENDCOMP
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbEquipeChDifer {
        string CO_MUNICIPIO FK
        string CO_AREA FK
        string SEQ_EQUIPE FK
        string CO_PROFISSIONAL_SUS FK
        string TP_CHDIFER FK
        string SEQ_CHDIFER
        string CNES_CHDIFER
        string CGHORAOUTR
        string DATA_ATU
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    tbTipoCgDifer {
        string TP_CHDIFER PK
        string DS_CHDIFER
    }
    tbAldeia {
        string CO_SEQ_ALDEIA PK
        string CO_POLO_BASE FK
        string CO_MUNICIPIO_IBGE FK
        string CO_TIPO_TERRA
        string CO_TIPO_AREA
        string CO_ESCRITORIO_LOCAL
        string NO_ALDEIA
        string NU_CEP
        string DT_INCLUSAO
        string DT_EXTINCAO
        string CO_TERRA_INDIGENA
        string NU_GRAU_LATITUDE
        string NU_MINUTO_LATITUDE
        string NU_SEGUNDO_LATITUDE
        string NU_GRAU_LONGITUDE
        string NU_MINUTO_LONGITUDE
        string NU_SEGUNDO_LONGITUDE
        string NU_ANO_CONTATO_INDIGENA
        string ST_REGISTRO_ATIVO
        string CO_ALDEIA_SIASI3
    }
    tbPoloBase {
        string CO_SEQ_POLO_BASE PK
        string CO_DSEI FK
        string CO_MUNICIPIO FK
        string DS_POLO_BASE
        string NU_GRAU_LATITUDE
        string NU_MINUTO_LATITUDE
        string NU_SEGUNDO_LATITUDE
        string NU_GRAU_LONGITUDE
        string NU_MINUTO_LONGITUDE
        string NU_SEGUNDO_LONGITUDE
        string DS_BAIRRO
        string DS_ENDERECO
        string NU_CEP
        string DS_COMPLEMENTO
        string NU_DDD1
        string NU_TELEFONE1
        string NU_DDD2
        string NU_TELEFONE2
        string NU_DDD_FAX
        string NU_FAX
        string DS_EMAIL
        string DT_INCLUSAO
        string DT_EXTINCAO
        string NO_CHEFE_POLO_BASE
        string DS_EMAIL_CHEFE
        string ST_ATENDIMENTO_SAUDE
        string ST_ESTRUTURA_FISICA
        string ST_COMUNICACAO_SIASI
        string ST_ENERGIA_ELETRICA
        string ST_REGISTRO_ATIVO
    }
    tbDsei {
        string CO_SEQ_DSEI PK
        string DS_DSEI
        string NU_GRAU_LATITUDE
        string NU_MINUTO_LATITUDE
        string NU_SEGUNDO_LATITUDE
        string NU_GRAU_LONGITUDE
        string NU_MINUTO_LONGITUDE
        string NU_SEGUNDO_LONGITUDE
        string DS_ENDERECO
        string DS_BAIRRO
        string NU_CEP
        string DS_EMAIL
        string DS_EMAIL_CHEFE
        string CO_MUNICIPIO_IBGE FK
        string NO_CHEFE_DSEI
        string DS_EXTENSAO
        string DS_COMPLEMENTO
        string NU_DDD1
        string NU_TELEFONE1
        string NU_DDD2
        string NU_TELEFONE2
        string NU_DDD_FAX
        string NU_FAX
        string DT_INCLUSAO
        string DT_EXTINCAO
        string ST_REGISTRO_ATIVO
    }
    rlEquipeAldeia {
        string CO_MUNICIPIO FK
        string CO_AREA FK
        string CO_SEQ_EQUIPE FK
        string CO_ALDEIA FK
        string CO_UNIDADE FK
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
    }
    rlEstabPoloAldeia {
        string CO_UNIDADE FK
        string CO_ALDEIA FK
        string CO_POLOBASE
        string DT_ATUALIZACAO
        string CO_USUARIO
        string DT_ATUALIZACAO_ORIGEM
        string CO_DSEI
    }
    tbEstabelecimento ||--o{ rlEquipeAldeia : "CO_UNIDADE"
    tbEquipe ||--o{ rlEquipeAldeia : "CO_MUNICIPIO, CO_AREA, CO_SEQ_EQUIPE"
    tbEstabelecimento ||--o{ rlEquipeNasfEsf : "CO_UNIDADE"
    tbEquipe ||--o{ rlEquipeNasfEsf : "CO_MUNICIPIO, CO_AREA, SEQ_EQUIPE"
    tbEquipe ||--o{ rlEstabEqpEmbarcacao : "CO_MUNICIPIO, CO_AREA, SEQ_EQUIPE"
    tbEstabelecimento ||--o{ rlEstabEqpUnidApoio : "CO_UNIDADE"
    tbEquipe ||--o{ rlEstabEqpUnidApoio : "CO_MUNICIPIO, CO_AREA, SEQ_EQUIPE"
    tbEquipe ||--o{ rlEstabEquipeMun : "CO_MUNICIPIO, CO_AREA, SEQ_EQUIPE"
    tbEstabelecimento ||--o{ rlEstabEquipeProf : "CO_UNIDADE"
    tbDadosProfissionalSus ||--o{ rlEstabEquipeProf : "CO_PROFISSIONAL_SUS"
    tbAtividadeProfissional ||--o{ rlEstabEquipeProf : "CO_CBO"
    tbEquipe ||--o{ rlEstabEquipeProf : "CO_MUNICIPIO, CO_AREA, SEQ_EQUIPE"
    tbEstabelecimento ||--o{ rlEstabPoloAldeia : "CO_UNIDADE"
    tbEstabelecimento ||--o{ rlNasfEsf : "CO_UNIDADE"
    tbEquipe ||--o{ rlNasfEsf : "CO_MUNICIPIO, CO_AREA, SEQ_EQUIPE"
    tbEstabelecimento ||--o{ tbEquipe : "CO_UNIDADE"
    tbDadosProfissionalSus ||--o{ tbEquipeAtendCompl : "CO_PROFISSIONAL_SUS"
    tbEquipe ||--o{ tbEquipeAtendCompl : "CO_MUNICIPIO, CO_AREA, SEQ_EQUIPE"
    tbDadosProfissionalSus ||--o{ tbEquipeChDifer : "CO_PROFISSIONAL_SUS"
    tbEquipe ||--o{ tbEquipeChDifer : "CO_MUNICIPIO, CO_AREA, SEQ_EQUIPE"
    tbMunicipio ||--o{ tbArea : "CO_MUNICIPIO"
    tbMunicipio ||--o{ tbSegmento : "CO_MUNICIPIO"
    tbSegmento ||--o{ tbArea : "CO_MUNICIPIO, CD_SEGMENTO"
    tbArea ||--o{ tbEquipe : "CO_MUNICIPIO, CO_AREA"
    tbTipoEquipe ||--o{ tbEquipe : "TP_EQUIPE"
    tbSubTipoEquipe ||--o{ tbEquipe : "CO_SUB_TIPO_EQUIPE"
    tbMotivoDesativEquipe ||--o{ tbEquipe : "CD_MOTIVO_DESATIV"
    tbGrupoEquipe ||--o{ tbTipoEquipe : "CO_GRUPO_EQUIPE"
    tbTipoEquipe ||--o{ tbTipoEqSubTipo : "TP_EQUIPE"
    tbSubTipoEquipe ||--o{ tbTipoEqSubTipo : "CO_SUB_TIPO_EQUIPE"
    tbTipoCgDifer ||--o{ tbEquipeChDifer : "TP_CHDIFER"
    tbPoloBase ||--o{ tbAldeia : "CO_POLO_BASE"
    tbMunicipio ||--o{ tbAldeia : "CO_MUNICIPIO_IBGE"
    tbDsei ||--o{ tbPoloBase : "CO_DSEI"
    tbMunicipio ||--o{ tbPoloBase : "CO_MUNICIPIO"
    tbMunicipio ||--o{ tbDsei : "CO_MUNICIPIO_IBGE"
    tbAldeia ||--o{ rlEstabPoloAldeia : "CO_ALDEIA"
    tbAldeia ||--o{ rlEquipeAldeia : "CO_ALDEIA"
```
