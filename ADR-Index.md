# Architecture Decision Records (ADR)

Registros de decisões de arquitetura do projeto: o "porquê" por trás de escolhas que têm trade-offs relevantes e não são óbvias a partir do código sozinho. Espelhado a partir de [`docs/adr/`](https://github.com/dufelizardo/mais_saude_publica/tree/main/docs/adr) no repositório principal; se algo divergir, o repositório é a fonte da verdade.

Cada ADR segue o formato leve de Michael Nygard:

- **Status**: Proposta, Aceita, Rejeitada, Substituída (por qual ADR) ou Obsoleta.
- **Contexto**: o problema, restrição ou situação que motivou a decisão.
- **Decisão**: o que foi decidido.
- **Trade-offs considerados**: as alternativas avaliadas e por que a escolhida venceu.
- **Consequências**: o que a decisão traz de bom e o que deixa como dívida ou pendência.

**Atualizado em:** 2026-11-20 (release v1.15.1, 223 ADRs).

## Índice

| ADR | Título | Status |
|---|---|---|
| [0001](ADR-0001-Restaurar-e-Refatorar) | Restaurar e refatorar o código apagado, em vez de reescrever do zero | Aceita |
| [0002](ADR-0002-Hierarquia-Autorreferenciada) | Modelar a hierarquia de 4 níveis como entidade única autorreferenciada | Aceita e implementada |
| [0003](ADR-0003-Clean-Architecture) | Adoção de Clean Architecture | Proposto |
| [0004](ADR-0004-Padroes-de-Projeto) | Adoção de padrões de projeto (Factory, Builder, Strategy, Repository) | Proposto |
| [0005](ADR-0005-Separacao-Dominio-JPA) | Separação entre entidades de domínio e entidades JPA | Proposto |
| [0006](ADR-0006-Seguranca-JWT) | Estratégia de segurança e autenticação com JWT | Substituída (0054) |
| [0007](ADR-0007-Deploy-Docker) | Estratégia de deploy com Docker e CI/CD | Proposto |
| [0008](ADR-0008-Frontend-Angular) | Escolha de front-end: Angular + TypeScript | Aceita (parcialmente implementada; testes substituídos pela 0077) |
| [0009](ADR-0009-Esferas-de-Gestao-do-SUS) | Renomear a hierarquia genérica (Zero/Um/Dois/Três) para as esferas de gestão do SUS (Federal/Estadual/Municipal/Regional) + criar o nível Unidade de Saúde | Aceita (parcialmente implementada) |
| [0010](ADR-0010-Fluxo-de-Branches-e-Pipeline) | Fluxo de branches (developer → qaa → homologacao → main) com pipeline de gate no GitHub Actions + troca de MySQL para PostgreSQL | Aceita e implementada |
| [0011](ADR-0011-Backlog-Fase-2) | Backlog de melhorias de branching/pipeline (Fase 2): PAT dedicado, feature/fix/hotfix, aprovações obrigatórias, testes de performance | Proposta |
| [0012](ADR-0012-Infraestrutura-Local-K3s) | Infraestrutura local (home-lab K3s + ArgoCD) para os 4 ambientes, resolvendo a pendência de URL persistente em QA/Homologação | Aceita e implementada (2026-09-10) |
| [0013](ADR-0013-Quinto-Nivel-Unidade-Saude) | Implementar o 5º nível (Unidade de Saúde) e o vínculo de supervisão regional | Aceita e implementada |
| [0014](ADR-0014-Modulo-Profissional-RH) | Módulo Profissional/RH com vínculo fraco resolvido por reconciliação | Aceita e implementada |
| [0015](ADR-0015-Pin-Imagens-SHA-ArgoCD) | Pinar imagens por SHA para sincronização automática do ArgoCD (sem SSH/restart manual) | Aceita e implementada |
| [0016](ADR-0016-Deploy-Frontend-Dev) | Deploy do front-end Angular no ambiente dev, em host separado | Aceita e implementada (dev, qaa, homologacao e prod) |
| [0017](ADR-0017-Matricula-Automatica-CPF-Nao-Unico) | Número de matrícula automático e CPF deixa de ser único em Profissional | Aceita e implementada |
| [0018](ADR-0018-App-Shell-Frontend-RH) | App shell de navegação e decisões de frontend da fatia 1 do módulo de RH | Aceita e implementada |
| [0019](ADR-0019-Vincular-Cargo-Lotacao-Cadastro) | Vincular cargo e lotação (e portanto salário) no cadastro de profissional | Aceita e implementada |
| [0020](ADR-0020-Tela-Central-Profissional) | Tela central do Profissional (fatia 2) | Aceita e implementada |
| [0021](ADR-0021-Fluxo-Transferencia-Lotacao) | Fluxo de transferência de lotação embutido no perfil, sem tela própria (fatia 3) | Aceita e implementada |
| [0022](ADR-0022-Composicao-Remuneratoria) | Endpoint calculado de composição remuneratória (fatia 4) | Aceita e implementada |
| [0023](ADR-0023-Afastamentos-Licencas-Perfil) | Afastamentos e Licenças no perfil (fatia 5) | Aceita e implementada |
| [0024](ADR-0024-Ponto-Filtro-Periodo) | Ponto com filtro de período (fatia 6a) | Aceita e implementada |
| [0025](ADR-0025-Folha-Pagamento-Competencia) | Folha de pagamento por competência (fatia 6b, fecha a fatia 6) | Aceita e implementada |
| [0026](ADR-0026-Historico-Funcional-Consolidado) | Histórico funcional consolidado (fatia 7) | Aceita e implementada |
| [0027](ADR-0027-Fatia-8-Treinamento-Avaliacao-SST-Recrutamento) | Fatia 8: Treinamento, Avaliação, SST, Recrutamento | Aceita e implementada |
| [0028](ADR-0028-Fatia-9-Beneficios) | Fatia 9: Benefícios (+ endpoint `encerrar` de AdesaoBeneficio) | Aceita e implementada |
| [0029](ADR-0029-Listagem-Edicao-Contato-Profissional) | Listagem de profissionais e edição de contato | Aceita e implementada |
| [0030](ADR-0030-Setor-Administrativo) | Setor Administrativo e relação com Unidade de Saúde | Aceita e implementada |
| [0031](ADR-0031-Perfil-Administrativo) | Perfil Administrativo por tipo de unidade | Aceita e implementada |
| [0032](ADR-0032-Catalogo-Capacidades-Administrativas) | Catálogo de capacidades administrativas | Aceita e implementada |
| [0033](ADR-0033-Processos-Administrativos) | Processos administrativos por capacidade | Aceita e implementada |
| [0034](ADR-0034-Integracao-Administrativo-RH) | Integração Administrativo ↔ RH sem duplicar Profissional | Aceita e implementada |
| [0035](ADR-0035-Responsabilidade-Administrativa) | Responsabilidade administrativa separada da lotação | Aceita e implementada |
| [0036](ADR-0036-Necessidade-de-Pessoal) | Necessidade de pessoal encaminhada ao RH | Aceita e implementada |
| [0037](ADR-0037-Criterio-Especializacao-Administrativa) | Critério para especialização administrativa | Proposta |
| [0038](ADR-0038-App-Shell-Dinamico-E-Telas-De-Frontend-Do-Setor-Administrativo) | App shell dinâmico e decisões de frontend do Setor Administrativo | Aceita e implementada |
| [0039](ADR-0039-Mapa-De-Dominios-E-Prioridades-De-Arquitetura) | Mapa de domínios do Mais Saúde Pública e prioridades de arquitetura | Aceita |
| [0040](ADR-0040-Paciente-Primeira-Entidade-Da-Assistencia) | Paciente: primeira entidade da onda Assistência | Aceita e implementada |
| [0041](ADR-0041-Atendimento-Registra-Entrada-Do-Paciente-Na-Rede) | Atendimento registra a entrada do paciente na rede | Aceita e implementada |
| [0042](ADR-0042-Agendamento-Independente-Do-Atendimento) | Agendamento, independente do Atendimento | Aceita e implementada |
| [0043](ADR-0043-Consulta-Registrada-Durante-O-Atendimento) | Consulta registrada durante o Atendimento | Aceita e implementada |
| [0044](ADR-0044-Procedimento-Realizado-Durante-A-Consulta) | Procedimento realizado durante a Consulta | Aceita (estendida pela ADR-0136: também direto no atendimento) |
| [0045](ADR-0045-Prontuario-Agregacao-De-Leitura) | Prontuário como agregação de leitura no backend | Aceita e implementada |
| [0046](ADR-0046-Telas-De-Frontend-Da-Onda-Assistencia) | Telas de frontend da onda Assistência | Aceita e implementada |
| [0047](ADR-0047-Triagem-Primeira-Entidade-Da-Enfermagem) | Triagem: primeira entidade do domínio Enfermagem | Aceita e implementada |
| [0048](ADR-0048-Evolucao-De-Enfermagem-Segunda-Entidade-Da-Enfermagem) | Evolução de Enfermagem: segunda entidade do domínio Enfermagem | Aceita e implementada |
| [0049](ADR-0049-Medicamento-Primeira-Entidade-Da-Farmacia) | Medicamento: primeira entidade do domínio Farmácia | Aceita e implementada |
| [0050](ADR-0050-Lote-Segunda-Entidade-Da-Farmacia) | Lote: segunda entidade do domínio Farmácia | Aceita e implementada |
| [0051](ADR-0051-Dispensacao-Terceira-Entidade-Da-Farmacia) | Dispensação: terceira entidade do domínio Farmácia | Aceita e implementada |
| [0052](ADR-0052-Tela-De-Pacientes-Lista-Mais-Painel-De-Detalhe) | Tela de Pacientes: lista + painel de detalhe, com estados "Em breve" | Aceita e implementada |
| [0053](ADR-0053-Criterio-De-Governanca-Para-Equipamentos-De-Saude) | Critério de governança para equipamentos de saúde (evitar lista plana em `TipoUnidadeDeSaude`) | Aceita (complementada pela 0115) |
| [0054](ADR-0054-Modelo-De-Identidade-Autorizacao-E-Auditoria) | Modelo de Identidade, Autorização e Auditoria (substitui a ADR-0006) | Proposta |
| [0055](ADR-0055-Primeira-Implementacao-De-Login-Usuario-Jwt-E-Toggle-Por-Ambiente) | Primeira implementação de login: `Usuario`, JWT e toggle por ambiente | Aceita e implementada (backend + frontend) |
| [0056](ADR-0056-Versao-Da-Release-Vem-Do-Pom-E-Release-Automatica) | Versão da release vem do `pom.xml`, e a release no GitHub passa a ser automática | Aceita e implementada |
| [0057](ADR-0057-Livro-De-Movimentacao-Do-Estoque-Da-Farmacia) | Livro de movimentação do estoque da Farmácia (auditoria de lotes) | Aceita e implementada |
| [0058](ADR-0058-Tela-Da-Farmacia-Abas-Gaveta-Lateral-E-Livro-De-Estoque) | Tela da Farmácia: abas, gaveta lateral e livro de estoque | Aceita e implementada |
| [0059](ADR-0059-Transferencia-De-Estoque-Entre-Unidades) | Transferência de estoque da Farmácia entre unidades | Revista pela 0061 |
| [0060](ADR-0060-Uma-Remessa-Um-Lote-Por-Unidade) | Uma remessa, um lote por unidade | Aceita e implementada |
| [0061](ADR-0061-Transferencia-Em-Duas-Etapas-Envio-E-Recebimento) | Transferência em duas etapas: envio, trânsito e recebimento conferido | Aceita e implementada |
| [0062](ADR-0062-Registros-Clinicos-Imutaveis-Com-Retificacao) | Registros clínicos imutáveis, com retificação | Aceita e implementada |
| [0063](ADR-0063-Tela-Atendimentos-Do-Agendamento-Ao-Prontuario) | Tela Atendimentos: do agendamento ao prontuário, com acolhimento | Aceita e implementada |
| [0064](ADR-0064-Administracao-De-Medicamento-Enfermagem-E-Farmacia) | Administração de medicamento: checagem de enfermagem ligada à Farmácia | Aceita e implementada |
| [0065](ADR-0065-Profissional-Preenchido-A-Partir-Do-Login) | Profissional preenchido a partir do login | Aceita e implementada |
| [0066](ADR-0066-Papeis-Permissoes-E-Escopo-Por-Unidade) | Papéis, permissões e escopo por unidade | Aceita e implementada (fatia 1 de 3) |
| [0067](ADR-0067-Autorizacao-Aplicada-Nas-Rotas-E-No-Escopo) | Autorização aplicada nas rotas e no escopo da unidade | Aceita e implementada (fatia 2 de 3; toggle desligado) |
| [0068](ADR-0068-Tela-Usuarios-E-Perfis) | Tela Usuários & Perfis e menu conforme as permissões | Aceita e implementada (fatia 3 de 3) |
| [0069](ADR-0069-Troca-De-Senha-E-Senha-Provisoria) | Troca de senha e senha provisória | Aceita e implementada |
| [0070](ADR-0070-Trilha-De-Auditoria) | Trilha de auditoria: registro | Aceita e implementada (fatia 1 de 2) |
| [0071](ADR-0071-Consulta-Da-Trilha-De-Auditoria) | Consulta da trilha de auditoria | Aceita e implementada (fatia 2 de 2) |
| [0072](ADR-0072-Tela-Profissionais-A-Partir-Do-Prototipo) | Tela Profissionais a partir do protótipo | Aceita e implementada (padronização do RH, 1 de 3) |
| [0073](ADR-0073-Catalogos-De-Rh-Em-Telas-Com-Abas) | Catálogos de RH agrupados em telas com o layout recente | Aceita e implementada (padronização do RH, 2 de 3) |
| [0074](ADR-0074-Telas-Do-Administrativo-Agrupadas) | Telas do Administrativo agrupadas com o layout recente | Aceita e implementada |
| [0075](ADR-0075-Cabecalho-Do-Perfil-Do-Profissional) | Cabeçalho do perfil do profissional no estilo do cartão | Aceita e implementada (padronização do RH, 3 de 3) |
| [0076](ADR-0076-Prontuario-Por-Vinculo-Assistencial) | Prontuário por vínculo assistencial e acesso justificado | Aceita e implementada (atrás de toggle, desligado) |
| [0077](ADR-0077-Testes-De-Frontend-Com-Robot-Framework) | Testes de frontend com Robot Framework | Aceita e implementada (base e primeiras telas) |
| [0078](ADR-0078-Sessoes-Encerradas-Na-Hora) | Sessões encerradas na hora: versão de sessão no token | Aceita e implementada |
| [0079](ADR-0079-Acoes-Escondidas-Sem-Permissao) | Telas só oferecem as ações que o perfil permite | Aceita e implementada |
| [0080](ADR-0080-Restricoes-De-Enum-Atualizadas-Na-Subida) | Restrições de enum atualizadas na subida | Substituída pela ADR-0090 |
| [0081](ADR-0081-Recuperacao-De-Senha-Por-Email) | Recuperação de senha por e-mail | Aceita e implementada (desligada até haver SMTP) |
| [0082](ADR-0082-Exportacao-E-Retencao-Da-Auditoria) | Exportação e retenção da trilha de auditoria | Aceita e implementada |
| [0083](ADR-0083-Edicao-De-Catalogos-De-Rh-E-Responsaveis-Por-Setor) | Edição de catálogos de RH e responsáveis por setor | Aceita e implementada |
| [0084](ADR-0084-Abas-Do-Perfil-No-Padrao-Novo-Dados-A-Ajustes) | Abas do perfil do profissional no padrão novo (Dados a Ajustes) | Aceita e implementada |
| [0085](ADR-0085-Abas-Do-Perfil-No-Padrao-Novo-Afastamentos-A-Sst) | Abas do perfil do profissional no padrão novo (Afastamentos a SST) | Aceita e implementada |
| [0086](ADR-0086-Abas-Do-Perfil-No-Padrao-Novo-Treinamentos-A-Historico) | Abas do perfil do profissional no padrão novo (Treinamentos a Histórico) | Aceita e implementada |
| [0087](ADR-0087-Regulacao-Do-Acesso-Backend) | Regulação do acesso: backend | Aceita e implementada |
| [0088](ADR-0088-Regulacao-Do-Acesso-Tela) | Regulação do acesso: tela | Aceita e implementada |
| [0089](ADR-0089-Regulacao-Agendamento-Desfecho-E-Vinculo) | Regulação do acesso: agendamento, desfecho e vínculo | Aceita e implementada |
| [0090](ADR-0090-Migracoes-Versionadas-Com-Flyway) | Migrações versionadas com Flyway | Aceita e implementada |
| [0091](ADR-0091-Agenda-Do-Profissional) | Agenda do profissional | Aceita e implementada |
| [0092](ADR-0092-Agenda-Do-Profissional-Tela) | Agenda do profissional: tela | Aceita e implementada |
| [0093](ADR-0093-Laboratorio-Backend) | Laboratório assistencial: backend | Aceita e implementada |
| [0094](ADR-0094-Laboratorio-Tela) | Laboratório assistencial: tela | Aceita e implementada |
| [0095](ADR-0095-Laboratorio-Prontuario-Laudo-Recoleta) | Laboratório assistencial: resultados no prontuário, laudo e recoleta | Aceita e implementada |
| [0096](ADR-0096-Alertas-Da-Auditoria) | Alertas da auditoria: detecção e análise | Aceita e implementada |
| [0097](ADR-0097-Alertas-Da-Auditoria-Tela) | Alertas da auditoria: tela | Aceita e implementada |
| [0098](ADR-0098-Leitos-E-Internacao-Backend) | Leitos e internação: backend | Aceita e implementada (parte 1 de 3) |
| [0099](ADR-0099-Leitos-E-Internacao-Tela) | Leitos e internação: tela | Aceita e implementada (parte 2 de 3) |
| [0100](ADR-0100-Leitos-E-Internacao-Prontuario) | Leitos e internação: prontuário e vínculo assistencial | Aceita e implementada |
| [0101](ADR-0101-Equipamentos-De-Saude-Backend) | Equipamentos de Saúde: backend | Aceita e implementada (parte 1 de 2) |
| [0102](ADR-0102-Equipamentos-De-Saude-Tela) | Equipamentos de Saúde: tela | Aceita e implementada |
| [0103](ADR-0103-Equipes-Backend) | Equipes de saúde: backend | Aceita e implementada (parte 1 de 4) |
| [0104](ADR-0104-Equipes-Tela) | Equipes de saúde: tela | Aceita e implementada (parte 2 de 4) |
| [0105](ADR-0105-Escalas-Backend) | Escalas: backend | Aceita e implementada (parte 3 de 4) |
| [0106](ADR-0106-Escalas-Tela) | Escalas: tela | Aceita e implementada (parte 4 de 4) |
| [0107](ADR-0107-Escalas-Intervalo-E-Modelos-De-Jornada) | Escalas: intervalo no turno e modelos de jornada | Aceita e implementada |
| [0108](ADR-0108-Territorio-E-Adscricao) | Território e Adscrição: domínio próprio | Aceita e implementada (F1 a F4 nas ADRs 0125 a 0129) |
| [0109](ADR-0109-Programas-Acoes-E-Linhas-De-Cuidado) | Programas, Ações e Linhas de Cuidado: domínio próprio | Aceita (desenho; P1 a P6 nas ADRs 0118, 0119, 0133, 0132, 0152 e 0141; domínio completo) |
| [0110](ADR-0110-Vigilancia-Em-Saude) | Vigilância em Saúde: domínio próprio (e Imunização reservada como #24) | Aceita (desenho; V1 na ADR-0124, V2 nas ADRs 0130 e 0131, V4 nas 0162 a 0164; V3 e V5 a fazer) |
| [0111](ADR-0111-Saude-Bucal) | Saúde Bucal: domínio assistencial especializado | Aceita e implementada (SB1 a SB5 nas ADRs 0134 a 0140) |
| [0112](ADR-0112-Saude-Mental) | Saúde Mental: domínio de atenção psicossocial | Aceita (desenho; SM1 a SM4 nas ADRs 0120 a 0123, SM5 na 0153 e SM6 na 0155; domínio completo) |
| [0113](ADR-0113-Emergencias-E-Desastres) | Gestão de Emergências e Desastres: coordenação extraordinária | Aceita (desenho; E1 a E3 nas ADRs 0156 a 0158, E5 na 0159 e E6 nas 0160 e 0161; E4 a fazer) |
| [0114](ADR-0114-Comunicacao-E-Educacao-Em-Saude) | Comunicação e Educação em Saúde: domínio próprio | Aceita (desenho; C1, C4 e C2 nas ADRs 0168, 0173 e 0174; C3, C5 e C6 a fazer) |
| [0115](ADR-0115-Modelo-Operacional-Dos-Equipamentos) | Modelo Operacional dos Equipamentos e reconciliação do mapa (#29 a #31) | Aceita (desenho; MO1 a MO4 nas ADRs 0117, 0165, 0166 e 0170; camada completa) |
| [0116](ADR-0116-Marco-Mapa-De-Dominios-Fechado) | Marco: mapa de domínios fechado e regra para novos domínios | Aceita |
| [0117](ADR-0117-Modelo-Operacional-Perfis-E-Capacidades) | Modelo operacional: perfis e capacidades da unidade (MO1) | Aceita e implementada |
| [0118](ADR-0118-Programas-Catalogo) | Programas de saúde: catálogo (P1) | Aceita e implementada |
| [0119](ADR-0119-Programas-Acompanhamento) | Programas de saúde: acompanhamento programático (P2) | Aceita e implementada |
| [0120](ADR-0120-Saude-Mental-Base) | Saúde Mental: base (SM1) | Aceita e implementada |
| [0121](ADR-0121-Saude-Mental-Pts-Intervencoes) | Saúde Mental: PTS, intervenções e rede de apoio (SM2) | Aceita e implementada |
| [0122](ADR-0122-Saude-Mental-Rede) | Saúde Mental: rede de atenção (SM4) | Aceita e implementada |
| [0123](ADR-0123-Saude-Mental-Risco-Crise) | Saúde Mental: risco com histórico, crise e internação psiquiátrica (SM3) | Aceita e implementada |
| [0124](ADR-0124-Vigilancia-Epidemiologica-Fundacao) | Vigilância epidemiológica: fundação (V1) | Aceita e implementada |
| [0125](ADR-0125-Territorio-Fundacao) | Território: fundação (F1) | Aceita e implementada |
| [0126](ADR-0126-Territorio-Mapa) | Território: mapa (F2) | Aceita e implementada |
| [0127](ADR-0127-Cadastro-Territorial) | Território: imóvel, domicílio e família (F3a) | Aceita e implementada |
| [0128](ADR-0128-Adscricao-E-Cobertura) | Território: adscrição e cobertura (F3b) | Aceita e implementada |
| [0129](ADR-0129-Escopo-Territorial) | Território: escopo territorial de acesso (F4) | Aceita e implementada (atrás de toggle, desligado) |
| [0130](ADR-0130-Vigilancia-Contatos-Local-E-Mapa) | Vigilância: contatos, local do caso e mapa (V2a) | Aceita e implementada |
| [0131](ADR-0131-Vigilancia-Surto-E-Medidas) | Vigilância: surto e medidas de controle (V2b) | Aceita e implementada |
| [0132](ADR-0132-Programas-Acoes-Programaticas) | Programas: ações programáticas (P4) | Aceita e implementada |
| [0133](ADR-0133-Programas-Campanhas) | Programas: campanhas (P3) | Aceita e implementada |
| [0134](ADR-0134-Saude-Bucal-Base) | Saúde Bucal: especialidade no atendimento e avaliação odontológica (SB1) | Aceita e implementada |
| [0135](ADR-0135-Saude-Bucal-Odontograma) | Saúde Bucal: odontograma com histórico (SB2) | Aceita e implementada |
| [0136](ADR-0136-Saude-Bucal-Procedimento-Odontologico) | Saúde Bucal: catálogo de procedimentos e procedimento odontológico (SB3a) | Aceita e implementada |
| [0137](ADR-0137-Saude-Bucal-Plano-De-Tratamento) | Saúde Bucal: plano de tratamento (SB3b) | Aceita e implementada |
| [0138](ADR-0138-Saude-Bucal-Encaminhamento-Pela-Regulacao) | Saúde Bucal: encaminhamento odontológico pela Regulação (SB4a) | Aceita e implementada |
| [0139](ADR-0139-Saude-Bucal-Tratamento-Protetico) | Saúde Bucal: tratamento protético (SB4b) | Aceita e implementada |
| [0140](ADR-0140-Saude-Bucal-Coletiva) | Saúde Bucal: saúde bucal coletiva (SB5) | Aceita e implementada |
| [0141](ADR-0141-Programas-Metas-E-Indicadores) | Programas: metas e indicadores programáticos (P6) | Aceita e implementada |
| [0142](ADR-0142-Indicadores-Bi-E-Gestao) | Indicadores, BI e Gestão: camada de leitura (domínio 19) | Aceita (desenho; BI1 a BI5 nas ADRs 0143, 0144, 0146, 0167 e 0175) |
| [0143](ADR-0143-Bi-Producao-Assistencial) | Indicadores e BI: produção assistencial por unidade (BI1) | Aceita e implementada |
| [0144](ADR-0144-Bi-Situacao-Operacional) | Indicadores e BI: situação operacional (BI2) | Aceita e implementada |
| [0145](ADR-0145-Saude-Da-Aplicacao-Para-O-Kubernetes) | Saúde da aplicação para as verificações do Kubernetes | Aceita e implementada |
| [0146](ADR-0146-Bi-Indicadores-Da-Rede) | Indicadores e BI: indicadores da rede (BI3) | Aceita e implementada |
| [0147](ADR-0147-Imunizacao) | Imunização: domínio próprio e fundação (I1) | Aceita (desenho; I1 implementada; I2 na ADR-0148; I3 na ADR-0149; I4 na ADR-0150; I5 a fazer) |
| [0148](ADR-0148-Imunizacao-Sala-De-Vacina) | Imunização: sala de vacina e cadeia de frio (I2) | Aceita e implementada |
| [0149](ADR-0149-Imunizacao-Cobertura-E-Campanhas) | Imunização: cobertura vacinal e campanhas (I3) | Aceita e implementada |
| [0150](ADR-0150-Imunizacao-Esavi) | Imunização: ESAVI e erro de imunização (I4) | Aceita e implementada |
| [0152](ADR-0152-Programas-Linhas-De-Cuidado) | Programas: linhas de cuidado (P5) | Aceita e implementada |
| [0153](ADR-0153-Saude-Mental-Caps-E-Raps) | Saúde Mental: CAPS e RAPS (SM5) | Aceita e implementada |
| [0154](ADR-0154-Intersetorialidade) | Intersetorialidade e Proteção Social: domínio e IS1 (catálogo e encaminhamento) | Aceita e implementada (IS1) |
| [0155](ADR-0155-Saude-Mental-Intersetorialidade-E-Indicadores) | Saúde Mental: intersetorialidade e indicadores (SM6) | Aceita e implementada |
| [0156](ADR-0156-Emergencias-Nucleo) | Emergências e Desastres: núcleo (E1) | Aceita e implementada |
| [0157](ADR-0157-Emergencias-Contingencia) | Emergências e Desastres: plano de contingência e ativação (E2) | Aceita e implementada |
| [0158](ADR-0158-Emergencias-Coordenacao) | Emergências e Desastres: ações, mobilização e capacidade emergencial (E3) | Aceita e implementada |
| [0159](ADR-0159-Emergencias-Desmobilizacao-E-Relatorio) | Emergências e Desastres: desmobilização e relatório pós-evento (E5) | Aceita e implementada |
| [0160](ADR-0160-Emergencias-Evento-De-Massa-E-Estruturas-Temporarias) | Emergências e Desastres: evento de massa e estruturas temporárias (E6a) | Aceita e implementada |
| [0161](ADR-0161-Emergencias-Epidemia-E-Exposicao-Ambiental) | Emergências e Desastres: painel da epidemia e exposição ambiental (E6b) | Aceita e implementada |
| [0162](ADR-0162-Vigilancia-Controle-De-Vetores) | Vigilância em Saúde: controle de vetores (V4a) | Aceita e implementada |
| [0163](ADR-0163-Vigilancia-Zoonoses-Animais) | Vigilância em Saúde: animais das zoonoses (V4b) | Aceita e implementada |
| [0164](ADR-0164-Vigilancia-Ambiental-Agua-E-Risco) | Vigilância em Saúde: vigilância ambiental, água e risco (V4c) | Aceita e implementada |
| [0165](ADR-0165-Modelo-Operacional-Servicos-Da-Unidade) | Modelo Operacional: serviços da unidade (MO2) | Aceita e implementada |
| [0166](ADR-0166-Modelo-Operacional-Ponto-Operacional) | Modelo Operacional: ponto operacional (MO3) | Aceita e implementada |
| [0167](ADR-0167-Bi-Relatorios) | Indicadores e BI: relatórios (BI4) | Aceita e implementada |
| [0168](ADR-0168-Comunicacao-Basica) | Comunicação: comunicação básica (C1) | Aceita e implementada |
| [0169](ADR-0169-Nomes-Amigaveis-Na-Rede-Local) | Nomes amigáveis na rede local (mDNS) | Aceita e implementada |
| [0170](ADR-0170-Modelo-Operacional-Dominios-Consultam-Capacidades) | Modelo Operacional: domínios consultam capacidades (MO4) | Aceita e implementada |
| [0171](ADR-0171-Limite-De-Leitos-Por-Capacidade) | Limite de leitos por capacidade | Aceita e implementada |
| [0172](ADR-0172-Documentos-Anexos) | Documentos: anexos do paciente (D1) | Aceita e implementada |
| [0173](ADR-0173-Educacao-Permanente) | Comunicação e Educação em Saúde: educação permanente (C4) | Aceita e implementada |
| [0174](ADR-0174-Campanhas-De-Comunicacao) | Comunicação e Educação em Saúde: campanhas de comunicação (C2) | Aceita e implementada |
| [0175](ADR-0175-Coordenacoes-E-Gerencia) | Indicadores e BI: coordenações e gerência (BI5) | Aceita e implementada |
| [0176](ADR-0176-Regulacao-De-Urgencia) | Regulação de urgência: central do 192, regulação médica, vaga zero e o SAMU pela crise | Aceita e implementada |
| [0177](ADR-0177-Estoque-E-Almoxarifado) | Estoque e Almoxarifado: desenho do domínio 13 e a ES1 (catálogo, lotes, livro, mínimo e alertas) | Aceita (ES1 implementada; ES2 na ADR-0189; ES3 na ADR-0191) |
| [0178](ADR-0178-Transporte-Sanitario) | Transporte Sanitário: desenho do domínio 16 e a T1 (frota, plantão das viaturas e a viatura no SAMU) | Aceita (T1 implementada; T2 na ADR-0190; T3 na ADR-0192) |
| [0179](ADR-0179-Gestao-Da-Rede-De-Atencao) | Gestão da Rede de Atenção: desenho do domínio 30 e a GR1 (oferta assistencial e cotas da PPI consumidas pela Regulação) | Aceita (GR1 implementada; GR2 e GR3 com aprovação) |
| [0180](ADR-0180-Laboratorio-Faixas-De-Referencia) | Laboratório: faixas de referência por sexo e idade, valores críticos e evolução do exame (L1) | Aceita (L1 implementada; L2 na 0181, L3 na 0182, L4 na 0183) |
| [0181](ADR-0181-Laboratorio-Ciencia-Critico-Entrega) | Laboratório: ciência de quem pediu, comunicação do valor crítico e entrega do resultado ao paciente (L2) | Aceita e implementada |
| [0182](ADR-0182-Exames-De-Imagem) | Laboratório e Diagnóstico: exames de imagem, com realização, laudo do radiologista e adendo (L3) | Aceita e implementada |
| [0183](ADR-0183-Laudo-Pdf-Assinado-E-Insumos) | Laboratório e Diagnóstico: laudo em PDF com assinatura eletrônica interna, verificação pública e insumos do Estoque (L4) | Aceita e implementada |
| [0184](ADR-0184-Regulacao-De-Leitos) | Regulação e Leitos: central de regulação de leitos entre unidades, reserva com prazo, vaga zero e faixa etária do leito (RL1) | Aceita e implementada |
| [0185](ADR-0185-Internacao-Eletiva-E-Censo) | Regulação e Leitos: internação eletiva com reserva de leito na janela de dois dias e censo diário fechado com versões (RL2) | Aceita e implementada |
| [0186](ADR-0186-Laudo-Aih) | Regulação e Leitos: laudo para solicitação de AIH, autorização interna por outro médico e número da faixa do gestor com dígito verificador (RL3) | Aceita e implementada |
| [0187](ADR-0187-Prescricao-Hospitalar) | Regulação e Leitos: prescrição hospitalar de 24 horas com medicamentos, dieta e cuidados, aprazamento, checagem pela enfermagem e pela nutrição com baixa opcional do lote, posto de enfermagem (RL4) | Aceita e implementada |
| [0188](ADR-0188-Ficha-Aph) | Regulação e Leitos: ficha clínica do atendimento pré-hospitalar na ocorrência com recurso, avaliação XABCDE, sinais vitais em série, procedimentos, medicamentos, desfecho, finalização e adendo (RL5) | Aceita e implementada |
| [0189](ADR-0189-Estoque-Central-Requisicao-Inventario) | Estoque: central de abastecimento pela capacidade do modelo operacional, requisição das unidades, transferência em duas etapas com divergência e inventário com fechamento e bloqueio (ES2) | Aceita e implementada |
| [0190](ADR-0190-Transporte-Eletivo-E-Tfd) | Transporte: solicitação de transporte eletivo (consulta, exame, sessões com recorrência, alta), TFD com laudo e Comissão de TFD, viagens com lugares, janela, embarques e quilometragem (T2) | Aceita e implementada |
| [0191](ADR-0191-Estoque-Nas-Emergencias) | Estoque nas emergências: o insumo mobilizado atendido pela requisição urgente à central ou pela transferência ligada, a reserva que as saídas comuns não tocam e o consumo extraordinário (ES3) | Aceita e implementada |
| [0192](ADR-0192-Transporte-Nas-Emergencias) | Transporte nas emergências: o pedido de veículo cedido pela frota, em serviço até a devolução com a quilometragem, a viagem eletiva barrada e a frota no detalhe da emergência (T3) | Aceita e implementada |
| [0193](ADR-0193-Emergencias-Vulneraveis-E-Deslocados) | Emergências: vulneráveis da área afetada calculados do Território, dos Programas e do Transporte, pacientes deslocados com destino, realocação, retorno, abrigos e encaminhamento intersetorial (E4a) | Aceita e implementada |
| [0194](ADR-0194-Emergencias-Redistribuicao-E-Regulacao) | Emergências: onde tem o medicamento e o material na rede, compromissos nas unidades afetadas fora de operação e a prioridade da emergência na fila da Regulação, dentro da mesma cor (E4b) | Aceita e implementada |
| [0195](ADR-0195-Educacao-Em-Saude) | Comunicação: educação em saúde na ação coletiva de Programas, com tema, conteúdos revisados, materiais distribuídos, microáreas alvo, campanha e avaliação da equipe (C3) | Aceita e implementada |
| [0196](ADR-0196-Avaliacao-Da-Comunicacao) | Comunicação: avaliação da campanha, com metas, alcance por canal, ações educativas, cobertura por território, efetividade, julgamento com os números congelados e dois relatórios no #19 (C6) | Aceita e implementada |
| [0197](ADR-0197-Redes-Tematicas-E-Referencia) | Gestão da Rede: redes temáticas (Urgência, Cegonha/Alyne, Pessoa com Deficiência, Doenças Crônicas) ligadas ao modelo operacional, com painel de lacunas, e referência estrutural com vigência, sugerida na autorização da Regulação (GR2) | Aceita e implementada |
| [0198](ADR-0198-Cobertura-Da-Rede) | Gestão da Rede: cobertura da rede e indicadores de pactuação por procedimento e por origem (população adscrita, cota por mil, fila, alertas e lacunas), com o relatório no #19 (GR3) | Aceita e implementada |
| [0199](ADR-0199-Vigilancia-Sanitaria-Fundacao) | Vigilância Sanitária: estabelecimento regulado com atividades e risco, licença sanitária e dispensa, denúncia, roteiro versionado e inspeção assinada com as irregularidades e o retorno; documentos da VISA (V3a, D2 parcial) | Aceita e implementada |
| [0200](ADR-0200-Processo-Sanitario-E-Medidas) | Vigilância Sanitária: auto de infração e processo administrativo sanitário (ciência, defesa e recurso em 15 dias, decisão com penalidades que valem no encerramento), interdição cautelar e apreensão, termos com verificação pública e o relatório no #19 (V3b) | Aceita e implementada |
| [0201](ADR-0201-Violencia-Comunicacao-Intersetorial) | Vigilância: a violência notificada gera a comunicação obrigatória (Conselho Tutelar, pessoa idosa, mulher) como encaminhamento intersetorial, com prazo de 24 horas, pendências e o indicador no #19 (V3c) | Aceita e implementada |
| [0202](ADR-0202-Qualidade-Do-Servico) | Qualidade do serviço de saúde: desenho (segurança do paciente, não conformidades e planos de ação, indicadores com metas e auditoria de protocolos) | Aceita (desenho) |
| [0203](ADR-0203-Seguranca-Do-Paciente) | Qualidade: segurança do paciente (RDC 36/2013): notificação de incidente anônima ou identificada, classificação ICPS, análise do Núcleo de Segurança do Paciente com causa raiz e o prazo do Notivisa (Q1) | Aceita e implementada |
| [0204](ADR-0204-Nao-Conformidades-E-Planos-De-Acao) | Qualidade: não conformidades com a origem (incidente, VISA na unidade da rede, auditoria, reclamação), análise 6M, plano 5W2H por ciclo, verificação de eficácia (PDCA), minhas ações, sugestões e painel (Q2) | Aceita e implementada |
| [0205](ADR-0205-Indicadores-De-Qualidade-E-Auditoria-De-Protocolos) | Qualidade: indicadores calculados com meta por unidade e série de 12 meses (sem base, nunca zero), checklists versionados e auditoria de adesão, origem indicador na não conformidade e relatório (Q3) | Aceita e implementada |
| [0206](ADR-0206-Imunizacao-Remanejamento-Lote-Rede-Crie) | Imunização: remanejamento entre salas em duas etapas com a temperatura da caixa, alerta de ESAVI pelo lote da rede, suspensão do lote em todas as salas e revogação da contraindicação pelo CRIE (I6) | Aceita e implementada |
| [0207](ADR-0207-Vigilancia-Saude-Do-Trabalhador) | Vigilância: o bloco do trabalho na notificação (ocupação, empregador, local e acidente), os agravos do trabalho no catálogo, o acompanhamento sorológico do material biológico e o acidente do servidor no RH ligado à notificação (V5a) | Aceita e implementada |
| [0208](ADR-0208-Vigilancia-Investigacao-Do-Trabalho) | Vigilância: a investigação do ambiente de trabalho com o nexo, as medidas com prazo e verificação, a comunicação à VISA sem os dados do trabalhador, o encaminhamento intersetorial, o risco ocupacional por empregador e os indicadores do trabalho (V5b) | Aceita e implementada |
| [0209](ADR-0209-Resiliencia-Do-Deploy) | Resiliência do deploy e alta disponibilidade: orçamento de recursos no CI, memória pelo limite do pod, CDS, produção com 2 réplicas e autoescala, prioridade, travas entre réplicas, Postgres com versão fixa e o vigia que abre issue quando um ambiente cai (R1) | Aceita e implementada |
| [0210](ADR-0210-Postgres-Se-Reinicia-Quando-Trava) | O Postgres se reinicia sozinho quando trava: `startupProbe` de 15 min e `livenessProbe` de 2 min com `pg_isready` | Aceita e implementada |
| [0211](ADR-0211-Intersetorialidade-Painel-Da-Rede) | Intersetorialidade: painel da rede por instituição (enviados, em aberto, sem retorno, taxa de resolução e tempo médio), lista de cobrança sem paciente e alerta na Sala de Situação (IS2) | Aceita e implementada |
| [0212](ADR-0212-Compras-Fornecedores-E-Solicitacoes) | Compras, Contratos e Fornecedores: desenho do domínio 14 em três fatias e a CP1 (fornecedor com certidões e sanções do art. 156, solicitação de compra com sugestão pelo estoque, pesquisa de preços com a mediana) | Aceita (CP1 implementada) |
| [0213](ADR-0213-Compras-Contratacao-Atas-E-Contratos) | Compras: contratação das solicitações cotadas (resultado por item com fornecedor regular, homologação), atas de registro de preços e contratos com gestor e fiscal, saldo, aditivos dentro dos limites da Lei 14.133 e alertas (CP2) | Aceita e implementada |
| [0214](ADR-0214-Compras-Ordens-Recebimento-E-Painel) | Compras: ordem de fornecimento que reserva o saldo, recebimento provisório e definitivo pelo fiscal (art. 140) com entrada no Estoque e na Farmácia, ocorrências com o fornecedor (atraso automático, sanção), painel, alerta na Sala de Situação e "Meus contratos" (CP3) | Aceita e implementada |
| [0215](ADR-0215-Patrimonio-Bens-Tombamento-E-Transferencia) | Patrimônio e Manutenção: desenho do domínio 15 em três fatias; PM1 com o bem tombado, o termo de responsabilidade com histórico, a transferência entre unidades em duas etapas, o bem permanente comprado que nasce a tombar no recebimento, o vínculo com o veículo da frota, "Meus bens" e o papel Patrimônio | Aceita e implementada (PM1) |
| [0216](ADR-0216-Patrimonio-Manutencao) | Patrimônio: plano de manutenção (preventiva, calibração, segurança elétrica) com a ordem gerada na leitura; chamado corretivo por qualquer pessoa logada ("Meus chamados"); ordem de serviço interna ou por contrato de serviço, com o bem e o veículo em manutenção, as peças pelo Estoque, o custo e o tempo parado; papel Manutenção (PM2) | Aceita e implementada |
| [0217](ADR-0217-Patrimonio-Inventario-Baixa-E-Painel) | Patrimônio: inventário anual com comissão (conferência, achados, fechamento que corrige o setor, abre a transferência e sugere a baixa); baixa com motivo, processo e confirmação da gestão acima de R$ 10 mil; valor contábil estimado; painel e alerta de equipamento parado na Sala de Situação (PM3) | Aceita e implementada |
| [0218](ADR-0218-Financeiro-Dotacao-E-Empenho) | Financeiro: o domínio 17 acompanha a execução do Fundo Municipal de Saúde ao lado do SIAFIC (Decreto 10.540/2020), em três fatias; F1 com a dotação (suplementação e anulação), o empenho (reforço e anulação) e a ordem de fornecimento que consome o saldo do empenho; papel Financeiro | Aceita e implementada (F1) |
| [0219](ADR-0219-Financeiro-Liquidacao-E-Pagamento) | Financeiro: a fila a liquidar dos atestos (recebimento definitivo, ordem de serviço por contrato, diária do TFD), a liquidação com as retenções e a avulsa, o pagamento com a ordem cronológica (Lei 14.133/2021, art. 141), as diárias do TFD com o credor pessoa física, os restos a pagar e a execução do exercício (F2) | Aceita e implementada |
| [0220](ADR-0220-Financeiro-Centros-De-Custo-E-Apuracao) | Financeiro: o centro de custo geral da unidade e o do setor (produtivo, apoio, administrativo, PNGC), a apuração mensal por competência (pessoal pela lotação, consumo do Estoque e da Farmácia, serviços liquidados, manutenção, depreciação, diárias do TFD, avulsas pelo centro) que vira fotografia ao fechar, e o custo por atendimento e por paciente-dia contra a média do tipo (F3) | Aceita e implementada |
| [0221](ADR-0221-Financeiro-Rateio-Pngc) | Financeiro: o rateio do PNGC em degraus, dos administrativos e de apoio para os produtivos da unidade, pelo critério do centro (pessoas, custo direto, área, requisições), com o não rateado; a lotação por setor no RH; a unidade mista separa o custo por paciente-dia do custo por atendimento (F4) | Aceita e implementada |
| [0222](ADR-0222-Manual-Do-Usuario-Bilingue) | Manual do usuário em `docs/manual/`, em português (fonte) e inglês (espelho com os mesmos nomes), pela ordem do menu, com a versão da release e a verificação na CI; primeiros passos (M1) | Aceita e implementada |
| [0223](ADR-0223-Busca-De-Copias) | Busca de cópias públicas: cinco marcadores únicos (backend, frontend, Robot, manual e ADRs), a lista na variável `CANARIOS` do repositório e um workflow semanal que abre issue quando algum aparece fora daqui | Aceita e implementada |
| [0224](ADR-0224-Licenca-E-Aviso-De-Autoria) | Licença GPL-3.0-only declarada (`NOTICE`, `README`, `pom.xml`, `package.json`) e aviso de autoria de Eduardo Felizardo Cândido; a troca para a AGPL-3.0 fica com o titular | Aceita e implementada |

As ADRs 0003 a 0008 formam um roadmap de arquitetura futura (não implementado) — ver notas de reconciliação em cada arquivo. A prioridade original (0003, 0006 e 0007 antes de novos domínios de negócio) nunca foi seguida na prática — RH e Administrativo foram construídos inteiros sem ela — e foi formalmente revisitada pela ADR-0039: convenção flat reafirmada (0003 não adotado), segurança conscientemente adiada mesmo para o domínio clínico (0006). 0008 (front-end) é a de menor prioridade e segue parcialmente implementada.

As ADRs 0030 a 0037 formam o roadmap do Setor Administrativo. 0030-0036 (Fases 1-6) já foram implementadas; 0037 (Fase 7+) ainda não — ver [`docs/administrativo/ESCOPO-ADMINISTRATIVO.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/administrativo/ESCOPO-ADMINISTRATIVO.md) para o contexto completo e a ordem de implementação planejada.

As ADRs 0040 a 0046 formam a onda Operação Assistencial (`Paciente`, `Atendimento`, `Agendamento`, `Consulta`, `Procedimento`, `Prontuário` e suas telas de frontend) — backend e frontend completos — ver [`docs/assistencia/ESCOPO-ASSISTENCIA.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/assistencia/ESCOPO-ASSISTENCIA.md) para o estado atual. As ADRs 0047 e 0048 formam o início do domínio Enfermagem (`Triagem`, `EvolucaoEnfermagem`), reaproveitando a mesma agregação de Prontuário — ver [`docs/enfermagem/ESCOPO-ENFERMAGEM.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/enfermagem/ESCOPO-ENFERMAGEM.md) para o estado atual. As ADRs 0049 a 0051 formam o início do domínio seguinte, Farmácia (`Medicamento`, `Lote`, `Dispensacao`), que desbloqueia `AdministracaoDeMedicamento` em Enfermagem — ver [`docs/farmacia/ESCOPO-FARMACIA.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/farmacia/ESCOPO-FARMACIA.md) para o estado atual; a ADR-0057 acrescenta o livro de movimentação do estoque (`MovimentacaoFarmacia`: entrada, dispensação, perda e ajuste de inventário imutáveis, com trava contra venda dupla), revendo o contador simples da ADR-0050; a ADR-0058 é a tela da Farmácia (abas de estoque, dispensações, medicamentos e livro de estoque, com gaveta lateral compartilhada); a ADR-0059 acrescenta a transferência de estoque entre unidades (saída e entrada ligadas no livro, lote da mesma remessa no destino); a ADR-0060 garante uma remessa por unidade (entrada soma no lote existente, trava da unidade, índice único e incorporação auditável de duplicados antigos); a ADR-0061 torna a transferência auditável em duas etapas (envio em trânsito, recebimento conferido por outro profissional com divergência registrada, ou cancelamento com estorno). A ADR-0062 torna imutáveis os registros clínicos (triagem, evolução, consulta e procedimento): correção vira retificação com motivo, o desfecho do procedimento vira evento próprio, e o atendimento ganha resumo clínico e fecha o agendamento de origem. A ADR-0063 junta Atendimentos, Agendamentos, Consultas, Procedimentos e Prontuário numa tela só (abas + atendimento em gaveta larga), com Acolhimento indo direto para a triagem. A ADR-0064 liga Enfermagem e Farmácia: a checagem do medicamento prescrito (administrado com lote, dose e via, ou não administrado com motivo) baixa o lote da unidade pelo livro, com estorno na retificação, e aparece na aba Medicação. A ADR-0065 abre a frente de identidade: `GET /auth/eu` informa quem está logado e o profissional de mesmo CPF, e as telas preenchem a matrícula dos registros com ele. A ADR-0066 implementa papéis, permissões e escopo por unidade (fatia 1 de 3): catálogo de 22 permissões e 8 papéis padrão semeados (técnico de enfermagem sem classificação de risco nem evolução; administrador da plataforma sem dado de saúde), atribuição com escopo herdado pela hierarquia e revogação auditável, e o cálculo de autorização — ainda sem exigir permissão nas rotas (fatia 2) e sem a tela Usuários & Perfis (fatia 3). A ADR-0067 é a fatia 2: permissão por rota (negado por padrão), escopo da unidade nos serviços e nas listagens, retificação só pelo autor ou supervisão, recebimento de transferência só no destino e concessão dentro do próprio escopo — atrás do toggle `app.security.authorization.enabled`, desligado em todos os ambientes até os acessos serem concedidos. A ADR-0068 fecha a frente com a tela Usuários & Perfis (protótipo `Usuarios.html`: usuários, perfis com a matriz de permissões por módulo, concessão e revogação por escopo), o cadastro e o desbloqueio de usuário, e o menu que só mostra o que as permissões liberam quando a autorização está ligada. A ADR-0070 abre a Auditoria: um evento imutável por alteração, por leitura do detalhe de dado de saúde ou pessoal, por recusa (403) e por login, com quem, quando, registro, paciente, unidade e origem — sem guardar conteúdo; a ADR-0071 dá a consulta (tela Auditoria com filtros, "Quem acessou" no atendimento, permissão `AUDITORIA.CONSULTAR` fora de todos os perfis padrão, escopo por unidade e a própria consulta registrada). A ADR-0069 acrescenta a troca da própria senha e a senha provisória (cadastro e redefinição pela administração exigem troca no primeiro acesso; até lá a API só atende /auth). A ADR-0072 começa a padronizar as telas de RH pelo protótipo `Profissionais.html`: quadro em cartões ou lista com categoria pelo conselho, lotação e afastamento vigentes (`GET /profissional/quadro`), e cadastro e desligamento em gavetas da mesma tela. A ADR-0073 agrupa os catálogos de RH em Cargos & salários, Benefícios, Desenvolvimento e Recrutamento (abas, indicadores, subpáginas e cadastros em gaveta) e refaz a Folha de pagamento no mesmo layout — o menu de RH cai para 6 itens. A ADR-0074 faz o mesmo no Administrativo: Setores ganha a aba Responsabilidades, Capacidades, Processos, Perfis e Perfil por tipo de unidade viram a tela Modelo administrativo, e Necessidades de pessoal é refeita — o menu cai de 7 para 3 itens. A ADR-0075 fecha a padronização do RH com o cabeçalho do perfil do profissional no estilo do cartão (categoria, situação, lotação vigente e jornada), sem mexer nas 13 abas. A ADR-0076 resolve a pendência da ADR-0054 sobre acesso contextual: o prontuário completo passa a exigir vínculo assistencial (atendimento na unidade, profissional do atendimento ou do agendamento), com "quebra de vidro" — acesso justificado por 4 horas, auditado como `ACESSO_JUSTIFICADO` — e a permissão `PRONTUARIO.CONSULTAR_SEM_VINCULO` fora dos papéis padrão, atrás do toggle `app.security.prontuario-por-vinculo.enabled`. Para ligar a exigência num ambiente, siga o guia [`docs/acesso/GUIA-LIGAR-AUTORIZACAO.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/acesso/GUIA-LIGAR-AUTORIZACAO.md). A ADR-0052 redesenha a tela de Pacientes (fase F7 da onda Assistência, ver `ESCOPO-ASSISTENCIA.md`) com o layout lista+painel de detalhe e o padrão "Em breve" para seções sem backend ainda. A ADR-0053 reconcilia o levantamento de ~30 equipamentos de saúde (base CNES) trazido pelo usuário — generaliza o critério de 4 pontos da ADR-0037 para toda a plataforma (quando um equipamento novo vira valor de `TipoUnidadeDeSaude`, capacidade catalogada ou especialização de domínio própria), sem implementar nenhum equipamento novo — ver [`../MAPA-DE-EQUIPAMENTOS-DE-SAUDE.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/MAPA-DE-EQUIPAMENTOS-DE-SAUDE.md). A ADR-0054 formaliza o modelo de Identidade, Autorização e Auditoria (RBAC + escopo organizacional + catálogo de permissões como dado + auditoria enriquecida), substituindo o modelo de 4 roles fixas da ADR-0006 — decisão de forma apenas, implementação continua adiada até revisitar antes de produção com dado real de paciente (ADR-0039). A ADR-0055 implementa `Usuario`, login por CPF/matrícula, JWT, o toggle `app.security.enabled` por ambiente e a tela de Login (backend + frontend) — sem RBAC granular ainda. O toggle já está ligado no overlay `dev` (requer o `Secret` `app-secrets` provisionado no cluster); `qaa`/`homologacao`/`prod` ligam quando o usuário decidir promover cada ambiente.

Ver também [`DER-atual.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/adr/DER-atual.md) (schema real implementado hoje, corrigido pela ADR-0053 para refletir os 12 valores reais de `TipoUnidadeDeSaude`), [`DER.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/adr/DER.md) (modelo de dados clínico, revisado pela ADR-0039, com apêndice expandido pela ADR-0053), [`../MAPA-DE-DOMINIOS.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/MAPA-DE-DOMINIOS.md) (mapa dos 31 itens da plataforma inteira e ordem de implementação) e [`../MAPA-DE-EQUIPAMENTOS-DE-SAUDE.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/MAPA-DE-EQUIPAMENTOS-DE-SAUDE.md) (levantamento completo de equipamentos de saúde).

<!-- origem: msp-ea789db5cc -->
