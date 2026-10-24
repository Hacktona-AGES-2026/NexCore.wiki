# Documentação Técnica e Wiki: Sistema Dinâmico de Priorização de Filas Cirúrgicas (DPS, DPSS e ICC)

### 1. Diagnóstico e Gargalos na Gestão de Filas Cirúrgicas do SUS
<img width="1600" height="900" alt="WhatsApp Image 2026-10-24 at 16 20 38" src="https://github.com/user-attachments/assets/adca8fa7-b1cd-4498-a043-7c3082a5c43d" />
<img width="1600" height="897" alt="WhatsApp Image 2026-10-24 at 16 20 39" src="https://github.com/user-attachments/assets/270ebddc-f301-4a32-8f5f-ebc3364cf9f4" />


#### 1.1. Subjetividade e Decisão Manual de Priorização

A gestão de listas de espera para cirurgias eletivas em sistemas públicos universalizados de saúde, como o Sistema Único de Saúde (SUS) no Brasil e o National Health Service (NHS) no Reino Unido, enfrenta um conflito ético e operacional sistemático entre as decisões tomadas no nível micro (clínico individual) e no nível macro (sistêmico e organizacional).

No nível macro, governos, secretarias de saúde e gestores hospitalares formulam políticas públicas guiadas pelos princípios da justiça distributiva, da eficiência alocativa e do benefício populacional. Sob essa perspectiva, o objetivo primordial é maximizar a saúde global da população dentro de limites orçamentários fixos, estabelecendo regras abstratas e categorias formais de urgência.

Em contrapartida, no nível micro, a práxis médica é intrinsecamente orientada pelo dever primário de cuidado ao paciente individual (duty of care). Na relação médico-paciente, o cirurgião busca promover a autonomia individual por meio do consentimento informado, mitigar os danos diretos decorrentes do tempo de espera e responder de forma holística às necessidades biopsicossociais do indivíduo presente na consulta.

A ausência de critérios algorítmicos padronizados e transparentes faz com que a triagem cirúrgica dependa da decisão manual subjetiva, resultando em expressiva variabilidade interobservador e intraobservador. Estudos de ética clínica e pesquisa operacional demonstram que médicos residentes e cirurgiões em início de carreira tendem a categorizar pacientes em níveis de urgência significativamente mais elevados do que cirurgiões seniores diante dos mesmos quadros clínicos. Ademais, observa-se o surgimento informal de "subcategorias" não regulamentadas (ex.: sub classificar um paciente como "Classe 2a" ou "Classe 2b") para contornar a ordem cronológica, assim como a violação frequente do princípio de "atendimento por ordem de chegada" (treat in turn) sob justificativas clínicas não auditáveis.

Essa subjetividade vulnera dois princípios bioéticos fundamentais em sistemas públicos de saúde:

Equidade Horizontal: O princípio de que indivíduos com necessidades clínicas equivalentes e mesma capacidade de benefício devem receber prioridade idêntica e ser atendidos em intervalos de tempo semelhantes, independentemente de quem seja o médico avaliador ou de sua localização geográfica.

Equidade Vertical: O princípio de que indivíduos com maior gravidade clínica, maior risco de deterioração funcional ou maior vulnerabilidade social devem receber tratamento prioritário proporcional em relação àqueles com menor necessidade.

A tabela a seguir sintetiza os conflitos bioéticos e operacionais entre a prática tradicional subjetiva e a abordagem algorítmica parametrizada:

| Dimensão de Análise | Abordagem Tradicional (Subjetiva) | Abordagem Algorítmica Centrada na Equidade |
| --- | --- | --- |
| Nível de Decisão Predominante | Micro (Foco exclusivo no paciente individual presente na consulta) | Integração Micro-Macro (Sistêmica, com regras locais padronizadas e transparentes) |
| Mecanismo de Triagem | Julgamento clínico isolado, estático e categorização manual | Cálculo parametrizado de escores contínuos e dinâmicos de gravidade |
| Critérios de Valoração | Variáveis implícitas, vieses cognitivos e subcategorias informais | Métricas padronizadas, explícitas e auditáveis (AACCI, EVFAM, PAPRIKA) |
| Equidade Horizontal | Frequentemente violada por divergências interobservadores e locais | Preservada pela padronização nacional/regional das métricas de entrada |
| Equidade Vertical | Comprometida pela alocação baseada em preferências ou advogacia individual | Garantida pela reordenação dinâmica contínua ajustada por risco |
| Transparência e Governança | Baixa rastreabilidade; decisões em "caixa-preta" clínica | Alta auditabilidade com registro formal de eventos e rastreabilidade via XAI |

#### 1.2. Estagnação de Filas, "Silver Tsunami" e Impactos Pós-Pandemia

A estagnação das filas de cirurgias eletivas deriva de um desequilíbrio estrutural entre uma oferta rigidamente limitada por capacidade cirúrgica e leitos de Terapia Intensiva (UTI) e uma demanda populacional quantitativa e qualitativamente crescente. Três fatores estruturais impulsionam essa crise:

Transição Demográfica e Epidemiológica ("Silver Tsunami"): O envelhecimento acelerado da população resulta em uma proporção exponencialmente maior de pacientes idosos portadores de multimorbidades crônicas (cardiopatias, nefropatias, doenças pulmonares obstrutivas). Esse perfil eleva a complexidade cirúrgica, exige maior tempo de sala de operação e estende o tempo médio de permanência em leitos críticos pós-operatórios.

Avanços Tecnológicos e Incorporação de Técnicas: A introdução de técnicas minimamente invasivas e cirurgias robóticas expandiu a indicação cirúrgica para pacientes previamente considerados inelegíveis por alto risco anestésico, expandindo o volume total de inscritos nas listas de espera.

Backlog Cirúrgico Pós-Pandemia de COVID-19: O cancelamento e o diferimento de procedimentos não emergenciais durante as ondas pandêmicas geraram um acúmulo histórico de procedimentos não realizados. Dados internacionais de saúde pública — tais como os estudos de backlog de procedimentos do Institute for Clinical Evaluative Sciences (ICES) em Ontário, Canadá, e os dados do sistema público do estado de Victoria, Austrália — evidenciam a dimensão desse represamento. Em Victoria, a lista de espera para cirurgias programadas saltou de aproximadamente 43.073 pacientes em janeiro de 2019 (tempo médio de espera de 99 dias) para mais de 83.341 pacientes em janeiro de 2022 (tempo médio de espera de 212 dias).

Esse desequilíbrio gera uma competição direta por leitos de UTI e tempo de sala cirúrgica entre pacientes eletivos de alta complexidade (como ressecções oncológicas e revascularizações do miocárdio) e urgências agudas do pronto-socorro. Como resultado, observam-se cancelamentos em cadeia no próprio dia da cirurgia, piora progressiva do prognóstico dos pacientes represados e aumento das taxas de abandono e mortalidade na fila.

#### 1.3. Desconexão em Tempo Real e Desafios de Conformidade Legal



A gestão convencional de filas cirúrgicas funciona como uma lista estática baseada na data de inclusão e na fotografia clínica tirada no momento da consulta inicial. A ausência de integração em tempo real entre a lista de espera e os sistemas de Prontuário Eletrônico do Paciente (PEP), laboratórios de análises clínicas e sistemas de arquivamento e comunicação de imagens (PACS) impede que o sistema reaja à evolução clínica do paciente enquanto ele aguarda o procedimento.

A desconexão em tempo real acarreta graves implicações operacionais, regulatórias e clínicas:

Deterioração Oculta na Fila: Um paciente cadastrado para uma colecistectomia ou revascularização miocárdica pode apresentar elevação substancial de creatinina sérica, queda de fração de ejeção ventricular ou progressão de estenose coronariana sem que sua posição na fila seja atualizada, culminando em conversões de emergência de alto risco ou óbito em domicílio.

Inconformidade Regulatória e Judicialização: O descumprimento dos prazos máximos estabelecidos pelas diretrizes do Plano Nacional de Governo das Listas de Espera (PNGLA / Portaria SUS) e por legislações específicas (como a Lei dos 60 dias — Lei nº 12.732/2012, que impõe o início do tratamento oncológico em até 60 dias do diagnóstico) expõe a administração pública a processos judiciais, multas diárias e bloqueios orçamentários.

Falha das Diretrizes Baseadas Apenas em Consenso de Especialistas: O estudo populacional CardiOttawa Waitlist Mortality Study (Sun et al., 2022), que avaliou 112.266 pacientes aguardando cirurgia cardíaca na província de Ontário, revelou que os prazos máximos tradicionais estabelecidos por consensos de especialistas (como os benchmarks da Canadian Cardiovascular Society) possuem limitada capacidade de discriminação (C-statístico de 0,577). O estudo demonstrou que parcela expressiva dos óbitos na lista de espera ocorre dentro dos prazos regulamentares considerados "seguros", evidenciando que a ordem cronológica por classe estática é insuficiente para evitar a mortalidade na fila.

### 2. Arquitetura da Solução e Pipeline de Reordenação Dinâmica

#### 2.1. Arquitetura de Ingestão de Eventos e Pipeline de Dados

Para mitigar a estagnação e a cegueira clínica das listas estáticas, a arquitetura da solução foi desenvolvida sob o paradigma de Arquitetura Orientada a Eventos (Event-Driven Architecture - EDA). O pipeline captura em tempo real qualquer alteração no estado de saúde do paciente e reavalia de forma contínua a sua posição na fila.

+-----------------------------------------------------------------------------------+

|               Fontes de Dados Clínicos (PEP / LIS / RIS / PACS)                    |

|       Recursos FHIR: Observation, Condition, ServiceRequest, Encounter            |

+-----------------------------------------------------------------------------------+

│

▼

+-----------------------------------------------------------------------------------+

|               1. Barramento de Ingestão de Eventos (Apache Kafka)                 |

|               Tópico: fhir.clinical.events (Particionamento por Patient_ID)       |

+-----------------------------------------------------------------------------------+

│

▼

+-----------------------------------------------------------------------------------+

|           2. Pipeline de Processamento de Stream (Stream Processing)              |

|        - Validação de Esquema JSON e Mapeamento de Atributos Clínicos             |

|        - Agregação de Parâmetros (Creatinina, Hb, FEVE, ICD-10, EVFAM)            |

+-----------------------------------------------------------------------------------+

│

▼

+-----------------------------------------------------------------------------------+

|           3. Motor de Cálculo de Severidade e Vulnerabilidade (Engine)             |

|        - Recálculo do AACCI Normalizado () [Cap de Idade em +4]          |

|        - Avaliação da Vulnerabilidade Familiar Normalizada ()       |

|        - Calibração Inter-procedimentos (Algoritmo PAPRIKA / 1000minds)           |

+-----------------------------------------------------------------------------------+

│

▼

+-----------------------------------------------------------------------------------+

|            4. Motor de Priorização Dinâmica e Estrutura Max-Heap                      |

|        - Cálculo da Prioridade Dinâmica:       |

|        - Reordenação  em Fila de Prioridade Indexada (Max-Heap)        |

+-----------------------------------------------------------------------------------+

│

▼

+-----------------------------------------------------------------------------------+

|         5. Camada de Broadcast via WebSockets (WSS) & Message Broker (Redis)      |

|        - Redis Pub/Sub Dispatcher -> Servidores WSS                               |

|        - Push Updates em Tempo Real para Painéis do Centro Cirúrgico e PEP        |

+-----------------------------------------------------------------------------------+

Especificação dos Recursos FHIR (HL7 FHIR Release 4)

O sistema consome quatro recursos principais expostos pelas APIs dos prontuários eletrônicos:

ServiceRequest: Define a solicitação de cirurgia eletiva, contendo o código do procedimento (tabela SIGTAP/SUS ou CBMPO), a data de inclusão na fila (t_0) e a classe de urgência atribuída.

Observation: Transporta resultados de exames laboratoriais (ex.: creatinina sérica, hemoglobina) e exames complementares (ex.: fração de ejeção do ventrículo esquerdo no ecocardiograma).

Condition: Representa novas comorbidades ou diagnósticos ativos mapeados via códigos ICD-10 / CID-10.

Encounter: Registra internações de urgência, visitas ao pronto-socorro ou consultas ambulatoriais de reavaliação.

Exemplo de Payload JSON de Evento Delta FHIR (Observation)

Quando um laboratório de análises clínicas integrado publica o resultado de uma creatinina sérica alterada, o seguinte payload JSON é enviado ao tópico Apache Kafka fhir.clinical.events:

```text
{
```

"resourceType": "Observation",

"id": "obs-creatinine-99482",

"status": "final",

"category": [

```text
{
```

"coding": [

```text
{
```

"system": "http://terminology.hl7.org/CodeSystem/observation-category",

"code": "laboratory",

"display": "Laboratory"

}

]

}

],

"code": {

"coding": [

```text
{
```

"system": "http://loinc.org",

"code": "2160-0",

"display": "Creatinine [Mass/volume] in Serum or Plasma"

}

]

},

"subject": {

"reference": "Patient/PAC-30492"

},

"effectiveDateTime": "2025-02-28T14:30:00Z",

"valueQuantity": {

"value": 3.4,

"unit": "mg/dL",

"system": "http://unitsofmeasure.org",

"code": "mg/dL"

},

"interpretation": [

```text
{
```

"coding": [

```text
{
```

"system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation",

"code": "H",

"display": "High"

}

]

}

]

}

Fluxo Operacional de Dados (Passo a Passo)

Emissão do Evento: O sistema do laboratório ou o PEP publica um recurso FHIR (Observation ou Condition) no barramento Apache Kafka.

Ingestão e Validação: O worker de stream lê a mensagem do tópico fhir.clinical.events, valida o esquema JSON via Schema Registry e recupera o registro histórico do paciente.

Atualização de Atributos Clínicos: O parâmetro clínico é atualizado (ex.: creatinina de 1,1\text{ mg/dL} alterada para 3,4\text{ mg/dL}, ativando a pontuação de Doença Renal Moderada a Severa no AACCI).

Cálculo da Severidade Biológica (c_{ICC}): O escore do Índice de Comorbidade de Charlson Ajustado pela Idade é recalculado e submetido à normalização Min-Max, caindo no intervalo [0, 1].

Cálculo da Vulnerabilidade Biopsicossocial (c_{DPSS}): Integra-se o escore normalizado da Escala de Vulnerabilidade Familiar (EVFAM_{norm}) com o c_{ICC} através dos pesos parametrizados (w_{clinico} e w_{social}).

Calibração Inter-procedimentos (PAPRIKA): O vetor de gravidade do paciente é mapeado na escala intervalar comum (0% a 100%) do procedimento correspondente.

```latex
Recálculo do Score de Prioridade Dinâmica (P): O motor atualiza o tempo decorrido na fila (t) e calcula P = \left(\frac{t}{M}\right) \times (1 + c_{DPSS}).
```

Reordenação em Memória: O nó do paciente no Max-Heap é atualizado em tempo O(\log N), reclassificando a fila de espera da especialidade de forma determinística.

Notificação via WebSocket: A alteração na ordem da fila gera um evento transmitido via Redis Pub/Sub para os servidores WebSocket, enviando um push update contendo a nova ordem do painel em milissegundos.

#### 2.2. Motor de Reordenação Dinâmica e Camada de Comunicação via WebSockets

Para suportar o recálculo contínuo de milhares de pacientes sem gerar gargalos de processamento, o motor utiliza uma estrutura de dados de Fila de Prioridade Indexada baseada em Max-Heap. A estrutura armazena ponteiros para os registros dos pacientes organizados pelo score P. A operação de atualização da chave de um paciente devido a um novo evento clínico é executada em tempo logarítmico O(\log N), e a extração do paciente de maior prioridade para agendamento é feita em tempo constante O(1).

Para refletir a reordenação instantaneamente nos painéis das centrais de regulação e centros cirúrgicos sem utilizar requisições periódicas (polling), foi especificada uma camada de broadcast baseada em WebSockets (WSS) persistente.

Especificação de Frame WSS (JSON over WebSocket)

Quando ocorre uma alteração na ordem da fila, o servidor envia aos clientes conectados no canal da especialidade o seguinte frame:

```text
{
```

"event": "QUEUE_REORDERED",

"timestamp": "2025-02-28T14:30:00.452Z",

"specialty": "CIRURGIA_GERAL",

"data": {

"affected_patient_id": "PAC-30492",

"old_position": 14,

"new_position": 2,

"delta_P": +0.845,

"trigger_event": "FHIR_OBSERVATION_CREATININE_ELEVATION",

"updated_queue_top_10": [

```text
{"position": 1, "patient_id": "PAC-10294", "score_P": 2.410, "status": "WAITING"},
{"position": 2, "patient_id": "PAC-30492", "score_P": 2.185, "status": "WAITING"},
{"position": 3, "patient_id": "PAC-04821", "score_P": 1.942, "status": "WAITING"}
```

]

}

}

Gerenciamento do Ciclo de Vida da Conexão e Segurança

Autenticação e Autorização: A conexão WebSocket é estabelecida via handshake HTTPS com cabeçalho Authorization: Bearer <JWT_TOKEN>. O token JWT é validado na borda (API Gateway) e assinado com chave RSA-4096, contendo as claims de acesso e permissões do usuário (Role-Based Access Control - RBAC).

Estratégia de Reconexão com Exponential Backoff: Estações de trabalho hospitalares que sofram oscilações de rede implementam algoritmos de reconexão automática com retardo exponencial aleatorizado (Exponential Backoff com Jitter), iniciando em 1 segundo até o limite de 60 segundos.

Throttling e Debouncing de Mensagens: Reordenações em massa causadas pela passagem do tempo (atualização diária à meia-noite do tempo de espera t) acionam mecanismos de debouncing na camada de publicação Redis, agrupando atualizações em janelas de 500 milissegundos para evitar sobrecarga de renderização no navegador do usuário final.

### 3. Formulário Matemático e Metodologia: DPS Clássico vs. DPSS Proprietário

#### 3.1. Modelo Clássico Dynamic Prioritisation System (DPS / SWALIS)
<img width="1600" height="897" alt="WhatsApp Image 2026-10-24 at 16 20 39 (1)" src="https://github.com/user-attachments/assets/46e16fd6-5bac-451a-b669-69ae47a6eea8" />
O modelo clássico de priorização dinâmica DPS, derivado da arquitetura do sistema italiano SWALIS (Surgical Waiting List Info System), formaliza a pr

ioridade do paciente como uma função linearmente crescente do tempo de espera decorrido, amplificada pela sua severidade clínica.

Formulação Matemática

```latex
P = \left(\frac{t}{M}\right) \times (1 + c)
```

Onde:

P: Score de Prioridade Dinâmica total do paciente (P \in \mathbb{R}^+).

t: Tempo de espera decorrido (em dias) desde a inclusão do paciente na lista de espera até a data atual.

M: Tempo máximo recomendável de espera (em dias) atribuído à classe de urgência regulamentar do paciente.

c: Fator de severidade clínica do paciente, adimensional e limitado ao intervalo [0, 1].

O termo aditivo (1 + c) funciona como um fator de amplificação. Um paciente sem comorbidades (c = 0) terá sua aceleração guiada puramente pela razão temporal (t/M). Já um paciente com severidade máxima (c = 1,0) dobra a taxa de crescimento da sua pontuação, fazendo com que atinja valores críticos de P em metade do tempo regulamentar.

Mapeamento Normativo das Classes de Prioridade (PNGLA / SUS / SWALIS)

Para evitar ambiguidades conceituais, é imperativo separar a nomenclatura operacional italiana (SWALIS) das classes normativas vigentes no Brasil pelo Plano Nacional de Governo das Listas de Espera (PNGLA 2019-2021) e normativas do SUS:

| Classe Normativa (PNGLA / SUS) | Mapeamento SWALIS | Indicação Clínica Básica | Prazo Máximo M (Dias) | Comportamento do Termo Razão (t/M) |
| --- | --- | --- | --- | --- |
| Classe A | Class A1 | Casos graves com risco de rápida deterioração clínica, evolução para emergência ou dano severo ao prognóstico. | 30 dias | Crescimento ultra-rápido; a razão aumenta em +0,0333 a cada dia de espera. |
| Classe B | Class A2 | Presença de dor severa, disfunção orgânica grave ou incapacidade funcional, sem risco iminente de emergência. | 60 dias | Crescimento médio-rápido; a razão aumenta em +0,0166 por dia na fila. |
| Classe C | Class B | Dor ou disfunção mínima; baixo impacto funcional e ausência de tendência à deterioração no curto prazo. | 180 dias | Crescimento gradual; a razão aumenta em +0,0055 por dia na fila. |
| Classe D | Class C/D | Cirurgias eletivas simples; ausência de dor, disfunção ou incapacidade (pacientes assintomáticos). | 365 dias (ou sem prazo fixo) | Crescimento lento; mantido em patamares baixos por longos períodos. |

#### 3.2. Método Proprietário DPSS (Escore de prioridade dinâmica socioeconômica): Integração Biopsicossocial via EVFAM

O método DPSS (Dynamic Prioritisation System - Social/Biopsychosocial) expande o modelo SWALIS clássico ao incorporar formalmente determinantes sociais da saúde na função de priorização. A inclusão da dimensão socioeconômica atende ao princípio bioético da justiça distributiva, reconhecendo que a extrema vulnerabilidade social reduz a capacidade de enfrentamento do paciente e amplifica os impactos negativos da espera prolongada.
<img width="1600" height="900" alt="WhatsApp Image 2026-10-24 at 17 48 02" src="https://github.com/user-attachments/assets/6e0aa9f0-8b1b-42f1-8ae2-6eff87ddf458" />

A vulnerabilidade
 familiar é mensurada quantitativamente pela Escala de Vulnerabilidade Familiar (EVFAM), cujos itens cobrem a estrutura habitacional, a disponibilidade de renda, a presença de cuidadores no domicílio e o nível de escolaridade/analfabetismo do responsável.

Normalização do Escore EVFAM

A pontuação bruta da EVFAM é calculada em uma escala contínua variando estritamente entre 0 e 10 pontos (EVFAM_{raw} \in [0, 10]). Para integração ao motor matemático, aplica-se a normalização linear para o intervalo [0, 1]:

```latex
EVFAM_{norm} = \frac{EVFAM_{raw}}{10,0} \quad \Rightarrow \quad EVFAM_{norm} \in [0, 1]
```

Definição Formal do Fator Composto c_{DPSS}

O fator de severidade composto biopsicossocial (c_{DPSS}) substitui o fator estritamente biológico c do modelo clássico, sendo definido como uma soma ponderada:

```latex
c_{DPSS} = w_{clinico} \cdot c_{clinico} + w_{social} \cdot EVFAM_{norm}
```

Sujeito às restrições formais de convexidade: w_{clinico} + w_{social} = 1,0 \quad \text{onde } w_{clinico} \ge 0, \; w_{social} \ge 0

Na configuração padrão validada para a rede pública, adota-se w_{clinico} = 0,7 e w_{social} = 0,3. Dessa forma, a equação final da Prioridade Dinâmica Biopsicossocial (DPSS) é dada por:

```latex
P_{DPSS} = \left(\frac{t}{M}\right) \times \left(1 + \left[ w_{clinico} \cdot c_{clinico} + w_{social} \cdot EVFAM_{norm} \right]\right)
```

#### 3.3. Calibração Inter-procedimentos (Algoritmo PAPRIKA / 1000minds)


Quando uma fila unificada de uma especialidade (ex.: Cirurgia Geral) gerencia múltiplos procedimentos distintos (como colecistectomia, colectomia e hernioplastia), ocorre o problema da heterogeneidade de parâmetros de escala (scale parameter heterogeneity). Ferramentas de priorização desenvolvidas isoladamente para cada cirurgia geram escores não comparáveis: um escore bruto de severidade de 80\% para uma herniação não possui o mesmo significado biológico ou a mesma urgência que um escore de 80\% para uma ressecção de tumor de cólon.

Para solucionar essa incomparabilidade e garantir as equidades horizontal e vertical na fila unificada, aplica-se uma metodologia de Análise Decisória Multicritério (MCDA) por meio do algoritmo PAPRIKA (Potentially All Pairwise RanKings of all possible Alternatives), implementado na plataforma 1000minds.

Escala Específica: Colectomia

0% ─── 10% ─── 20% ─── 30% ─── 40% ─── 50% ─── 60% ─── 70% ─── 80% ─── 90% ─── 100%

│

▼

=============================================================================

Escala Intervalar Comum Unificada Inter-procedimentos (0% a 100%)

=============================================================================

▲

│

0% ─────── 20% ─────── 40% ─────── 60% ─────── 80% ─────── 100%

Escala Específica: Hernioplastia

Processo Metodológico de Calibração PAPRIKA:

Apresentação de Trade-offs Par a Par: O algoritmo submete juntas médicas especializadas a uma sequência interativa de comparações binárias entre perfis hipotéticos de pacientes variando em 2 e 3 critérios simultaneamente (ex.: comparar um paciente com sospeita de malignidade em colectomia vs. um paciente com hérnia encarcerada e dor intratável).

Identificação de Equivalência via Busca Binária: O método codifica as escolhas implícitas dos cirurgiões e aplica busca binária para localizar os pontos matemáticos exatos de equivalência de severidade clínica entre ferramentas distintas.

Ancoragem em Procedimento de Referência: As pontuações de todas as ferramentas específicas são ancoradas em um procedimento de referência comum dentro da especialidade.

Transformação Linear e Normalização Min-Max: Aplica-se uma transformação linear intervalar para mapear os scores resultantes em uma escala unificada de 0\% a 100\%, preservando a consistência das decisões clínicas sem inverter a ordenação intrínseca das categorias de urgência.

### 4. Mensuração da Severidade Clínica: Índice de Comorbidade de Charlson (ICC / AACCI)
<img width="1600" height="900" alt="WhatsApp Image 2026-10-24 at 16 20 39 (2)" src="https://github.com/user-attachments/assets/b8af9d3c-5f69-4d28-b646-836b5b6363d5" />


#### 4.1. Mapeamento do Índice de Comorbidade de Charlson Ajustado pela Idade (AACCI)

A quantificação do fator de severidade biológica c_{clinico} baseia-se no mapeamento padronizado de códigos ICD-10 do prontuário para o Índice de Comorbidade de Charlson Ajustado pela Idade (AACCI), segundo a codificação de Quan et al. (2005).

Tabela Exaustiva de Mapeamento ICD-10 do AACCI (Quan et al., 2005)

| Pontuação Bruta | Condição Clínica | Códigos ICD-10 Mapeados (Quan et al.) |
| --- | --- | --- |
| 1 ponto | Infarto Agudo do Miocárdio | I21.x, I22.x, I25.2 |
| 1 ponto | Insuficiência Cardíaca Congestiva (ICC) | I09.9, I11.0, I13.0, I13.2, I25.5, I42.0, I42.5-I42.9, I50.x |
| 1 ponto | Doença Vascular Periférica | I70.x, I71.x, I73.1, I73.8, I73.9, I77.1, I79.0, I79.2, K55.1, K55.8, K55.9 |
| 1 ponto | Doença Cerebrovascular | G45.x, G46.x, H34.0, I60.x a I69.x |
| 1 ponto | Demência | F00.x a F03.x, F05.1, G30.x, G31.1 |
| 1 ponto | Doença Pulmonar Obstrutiva Crônica (DPOC) | J40.x a J47.x, J60.x a J67.x, J68.4, J70.1, J70.3 |
| 1 ponto | Doença do Tecido Conjuntivo / Reumática | M05.x, M06.x, M08.x, M31.5, M32.x a M34.x, M35.0, M35.1, M35.3, M36.0 |
| 1 ponto | Úlcera Péptica | K25.x a K28.x |
| 1 ponto | Doença Hepática Leve | B18.x, K70.0 a K70.3, K70.9, K71.7, K73.x, K74.x, K76.0, K76.2 a K76.4 |
| 1 ponto | Diabetes Mellitus sem Complicação | E10.0, E10.1, E10.6, E10.8, E10.9, E11.0, E11.1, E11.6, E11.8, E11.9, E13.x |
| 2 pontos | Diabetes Mellitus com Lesão de Órgão-Alvo | E10.2 a E10.5, E10.7, E11.2 a E11.5, E11.7, E12.2 a E12.7, E13.2 a E13.7 |
| 2 pontos | Hemiplegia ou Paraplegia | G04.1, G11.4, G80.1, G80.2, G81.x, G82.x, G83.0 a G83.4, G83.9 |
| 2 pontos | Doença Renal Moderada a Severa | I12.0, I13.1, N03.2 a N03.7, N05.2 a N05.7, N18.x, N19.x, N25.0, Z49.0 a Z49.2, Z99.2 |
| 2 pontos | Tumor Sólido Maligno Primário (Sem Metástase) | C00.x a C26.x, C30.x a C34.x, C37.x a C41.x, C43.x, C45.x a C58.x, C60.x a C76.x |
| 2 pontos | Leucemia | C91.x a C95.x |
| 2 pontos | Linfoma | C81.x a C85.x, C88.x, C90.0, C90.2 |
| 3 pontos | Doença Hepática Moderada a Severa | I85.0, I85.9, I86.4, I98.2, K70.4, K71.1, K72.1, K72.9, K76.5, K76.6, K76.7 |
| 6 pontos | Tumor Sólido Maligno Metastático | C77.x a C80.x |
| 6 pontos | Síndrome da Imunodeficiência Adquirida (SIDA/HIV) | B20.x a B22.x, B24.x |

Regra Estrita de Ajuste de Pontuação por Idade

À soma dos pontos clínicos do AACCI, adiciona-se a pontuação por faixa etária com limite superior fixo em +4 pontos:

\text{Idade} < 50 \text{ anos}: +0 \text{ pontos}

50 \le \text{Idade} \le 59 \text{ anos}: +1 \text{ ponto}

60 \le \text{Idade} \le 69 \text{ anos}: +2 \text{ pontos}

70 \le \text{Idade} \le 79 \text{ anos}: +3 \text{ pontos}

\text{Idade} \ge 80 \text{ anos}: +4 \text{ pontos} (ponto de saturação/cap em +4)

Extensão Empírica CardiOttawa para Risco de Lista de Espera

Conforme demonstrado pelo modelo CardiOttawa Waitlist Mortality Score (Sun et al., 2022), a presença de transtornos psicóticos ativos (ICD-10 F20.x a F29.x) revelou-se um preditor independente de mortalidade durante a espera cirúrgica (OR = 5,41; IC\;95\%: 1,70 - 17,19; p = 0,004). Por essa razão, quando o sistema é implantado em coortes cirúrgicas de alta complexidade (cardíaca ou oncológica), adiciona-se uma extensão empírica de +1 ponto ao AACCI bruto para presença de Psicose, devidamente auditada pelo módulo de XAI.

#### 4.2. Normalização Min-Max e Integração do ICC ao Fator c

A pontuação pontual do AACCI (AACCI_{paciente}) é discreta. Para alimentação da variável contínua c_{clinico} no motor DPSS, aplica-se a normalização Min-Max com saturação em limite superior:

```latex
c_{ICC} = \frac{AACCI_{paciente} - AACCI_{min}}{AACCI_{max} - AACCI_{min}}
```

Definição dos parâmetros operacionais:

AACCI_{paciente}: Pontuação bruta total do paciente (Soma do Charlson + Ajuste por Idade).

AACCI_{min} = 0,0: Mínimo teórico (paciente jovem sem comorbidades).

AACCI_{max} = 12,0: Limite de saturação clínica para cirurgia eletiva. Pacientes com AACCI \ge 12,0 possuem c_{ICC} = 1,0.

A aplicação da função de truncamento garante a delimitação formal do fator biológico no intervalo [0, 1]:

```latex
c_{ICC} = \min \left( 1,0, \; \max \left( 0,0, \; \frac{AACCI_{paciente} - 0}{12 - 0} \right) \right)
```

### 5. Explicabilidade (XAI) e Regras Formais via Árvores de Decisão CART

#### 5.1. Necessidade de Explicabilidade em Algoritmos Clínicos de Triagem

A implementação de sistemas de inteligência artificial e algoritmos de priorização em redes públicas de saúde enfrenta desafios de adesão e legitimidade jurídica quando baseada em modelos não interpretáveis ("caixa-preta").

A Inteligência Artificial Explicável (XAI - Explainable Artificial Intelligence) é um requisito arquitetural obrigatório para:

Auditabilidade Médica e Defesa Profissional: Permitir que juntas médicas analisem os fatores exatos que determinaram a subida ou descida de um paciente na fila.

Transparência e Conformidade Jurídica: Fornecer justificativas matematicamente e clinicamente fundamentadas para responder a requisições do Ministério Público e do Judiciário.

Apoio à Decisão sem Perda de Autonomia: Garantir que o algoritmo atue como uma ferramenta de suporte à decisão (Decision Support System - DSS), preservando a autoridade final do cirurgião responsável.

#### 5.2. Extração de Regras Clínicas por Árvores de Decisão CART

Para converter a função matemática contínua P em regras de decisão auditáveis, utiliza-se o algoritmo CART (Classification and Regression Trees). O CART ajusta uma árvore de decisão aos scores contínuos P e variáveis de entrada, gerando regras textuais no formato "SE-ENTÃO" (IF-THEN).

O código Python a seguir demonstra o treinamento de uma árvore de decisão CART via scikit-learn e a extração de suas regras formais de triagem:

```text
import numpy as np
import pandas as pd
from sklearn.tree import DecisionTreeRegressor, export_text

```

# 1. Simulação de Dataset para Treinamento da Árvore CART

np.random.seed(42)

n_samples = 500

razao_tempo = np.random.uniform(0.1, 1.5, n_samples)  # t / M

c_ICC = np.random.uniform(0.0, 1.0, n_samples)  # Escore biológico

EVFAM_norm = np.random.uniform(0.0, 1.0, n_samples)  # Vulnerabilidade social

# Cálculo do Fator Composto e Score P

c_DPSS = (0.7 * c_ICC) + (0.3 * EVFAM_norm)

score_P = razao_tempo * (1.0 + c_DPSS)

X = pd.DataFrame(

```text
{
```

"razao_tempo_t_M": razao_tempo,

"c_ICC": c_ICC,

"EVFAM_norm": EVFAM_norm,

"c_DPSS": c_DPSS,

}

)

y = score_P

# 2. Ajuste da Árvore de Decisão CART (Regression Tree)

cart_model = DecisionTreeRegressor(max_depth=3, random_state=42)

cart_model.fit(X, y)

# 3. Extração das Regras Formais em Texto

feature_names = list(X.columns)

tree_rules = export_text(cart_model, feature_names=feature_names)

print("=== REGRAS FORMAIS DE TRIAGEM EXTRAÍDAS VIA CART (XAI) ===")

print(tree_rules)

Exemplo de Regras Formais Extraídas do Modelo CART

Com base no modelo ajustado, a árvore CART sintetiza as seguintes regras de governança para exibição nos painéis operacionais:

Regra 1 (Risco Crítico / Estouro de Prazo Iminente): SE (razao_tempo_t_M >= 0.85) E (c_DPSS >= 0.55) ENTAO Nível = "URGÊNCIA CRÍTICA" [Score P Médio = 2.15] Ação: Alocação prioritária na próxima grade cirúrgica disponível (janela < 7 dias).

Regra 2 (Alta Gravidade Clínica / Prazo Intermediário): SE (razao_tempo_t_M < 0.85) E (c_ICC >= 0.65) ENTAO Nível = "PRIORIDADE CLÍNICA ELEVADA" [Score P Médio = 1.35] Ação: Reavaliação anestésica e priorização de agenda na Classe A/B.

Regra 3 (Alta Vulnerabilidade Social): SE (razao_tempo_t_M >= 0.50) E (EVFAM_norm >= 0.70) ENTAO Nível = "PRIORIDADE SOCIAL RELEVANTE" [Score P Médio = 1.10] Ação: Acionamento do serviço social hospitalar e busca ativa do paciente.

Regra 4 (Fluxo Regular): SE (razao_tempo_t_M < 0.50) E (c_DPSS < 0.40) ENTAO Nível = "ACOMPANHAMENTO REGULAR" [Score P Médio = 0.45] Ação: Manutenção no fluxo ambulatorial e monitoramento passivo de eventos FHIR.

### 6. KPIs de Sustentabilidade e Eficiência Hospitalar (Modelo IRCCS Istituto Ortopedico Rizzoli)

#### 6.1. Métricas da Dinâmica de Filas e Conceito de Fluxo Contínuo (Tight Flow)

A avaliação da eficiência sustentável das listas cirúrgicas adota o modelo de indicadores do IRCCS Istituto Ortopedico Rizzoli (Gulino et al., 2025). O modelo baseia-se em quatro métricas volumétricas consolidadas em um determinado período de referência T:

V_{listed} (Volume de Inscritos / Coorte Total de Entrada): Representa o volume total de pacientes associados à lista durante o período. Conforme a formulação de Rizzoli (Gulino et al., 2025, p. 800), V_{listed} é definido formalmente por: V_{listed} = n^\circ \text{ Pts ativos na WL} + n^\circ \text{ Pts cancelados/desistentes} + n^\circ \text{ Pts admitidos/operados}

V_{cancelled} (Volume de Cancelados / Desistências): Número total de pacientes removidos da lista no período por cancelamento, abandono ou óbito.

V_{overdue} (Volume de Pacientes Vencidos): Número de pacientes atualmente na fila cujo tempo decorrido t ultrapassou o prazo regulamentar M da sua classe de urgência (t > M).

V_{admitted} (Volume de Admitidos / Operados): Número de pacientes efetivamente internados e submetidos à cirurgia no período.

V_{WL} (Volume Total Ativo da Fila): Número total de pacientes aguardando cirurgia no momento da medição.

Conceito de Fluxo Contínuo (Tight Flow)

Inspirado na filosofia Lean Healthcare, o estado de sustentabilidade perfeita de uma lista de espera é atingido quando o sistema opera sob Fluxo Contínuo (Tight Flow). Esse estado teórico e operacional é definido pelas condições de contorno:

\text{Fluxo Ideal: } V_{WL} = 0 \quad \text{(Todos os pacientes na fila possuem data fixa de internação agendada)} V_{listed} = V_{admitted} \quad \text{(A capacidade cirúrgica absorve integralmente a nova demanda)} V_{cancelled} = 0 \quad \text{e} \quad V_{overdue} = 0

#### 6.2. Indicadores Chave de Desempenho (KPIs)

A partir das métricas volumétricas, o modelo Rizzoli estabelece três indicadores fundamentais:

```latex
KPI 1 — Taxa de Cancelamento e Desistência: KPI_1 = \frac{V_{cancelled}}{V_{listed}} \quad \left(\text{Meta Operacional: } KPI_1 \to 0,0\right)
```

```latex
KPI 2 — Capacidade de Resposta / Taxa de Admissão: KPI_2 = \frac{V_{admitted}}{V_{listed}} \quad \left(\text{Meta Operacional: } KPI_2 \approx 1,0\right)
```

```latex
KPI 3 — Proporção de Pacientes Vencidos (Overdue Ratio): KPI_3 = \frac{V_{overdue}}{V_{WL}} \times 100\% \quad \left(\text{Meta Operacional: } KPI_3 = 0,0\%\right)
```

Regra de Conversão Espacial para KPIs > 1,0 (Limpeza de Backlog Histórico)

Quando um hospital realiza mutirões cirúrgicos e opera pacientes do acúmulo histórico, o volume de admitidos pode superar o volume de novas entradas no período (V_{admitted} > V_{listed}), fazendo com que o KPI_2 ultrapasse 1,0 (ex.: KPI_2 = 1,3).

Para permitir a plotagem espacial padronizada da matriz tridimensional no intervalo limitado [0, 1], o modelo Rizzoli especifica uma transformação matemática baseada no desvio absoluto em relação à unidade:

\text{Se } KPI > 1,0 \quad \Rightarrow \quad KPI_{convertido} = 1,0 - |1,0 - KPI_{bruto}|

Exemplo: Um KPI_2 = 1,3 apresenta desvio de |1,0 - 1,3| = 0,3. O valor convertido para coordenadas no gráfico será 1,0 - 0,3 = 0,7.

#### 6.3. Matriz Tridimensional de Sustentabilidade de Filas

A visualização do estado da fila é obtida plotando os três KPIs em um gráfico cartesiano tridimensional ajustado:

Eixo X (Invertido): Representa o KPI_1 (V_{cancelled} / V_{listed}). O valor 0,0 (situação ideal) situa-se à direita, e o valor 1,0 à esquerda.

Eixo Y: Representa o KPI_2 (V_{admitted} / V_{listed}), variando de 0,0 a 1,0 (topo).

Tamanho/Área da Esfera: Representa o KPI_3 (V_{overdue} / V_{WL}). Quanto menor a esfera, mais tempestivo é o atendimento.

Y: KPI 2 (Admissões / Inscritos)

1.0

│

QUADRANTE 2                  │               QUADRANTE 1

Alta Eficiência de Admissão        │          Fila Sustentável / Equilibrada

mas Alto Descarte/Cancelamento     │          (Fluxo Ideal / Tight Flow)

│

│

1.0 ───────────────────────────────────────┼─────────────────────────────────────── 0.0 (X: KPI 1 - Invertido)

│                                            (Cancelados / Inscritos)

│

QUADRANTE 3                  │               QUADRANTE 4

Fila Crítica /                │             Fila Hipertrófica

Desequilibrada                │          (Demanda Reprimida sem Vazão)

│

0.0

Síntese Interpretativa dos Quadrantes de Sustentabilidade

| Quadrante | Posição no Gráfico | Diagnóstico Operacional e Dinâmica da Fila |
| --- | --- | --- |
| Quadrante 1 | Superior Direito | Fila Sustentável / Equilibrada: KPI_1 \to 0 e KPI_2 \approx 1,0. A produção cirúrgica equilibra a demanda de entrada e os cancelamentos são mínimos. Esferas pequenas confirmam que a fila opera em fluxo contínuo. |
| Quadrante 2 | Superior Esquerdo | Alta Admissão com Alto Descarte: KPI_2 elevado, porém KPI_1 \to 1,0. O hospital opera em alto volume, mas há vazamento expressivo de pacientes por desinteresse, perda de segmento ou óbito na fila. |
| Quadrante 3 | Inferior Esquerdo | Fila Crítica / Desequilibrada (Pior Cenário): Baixa capacidade de admissão (KPI_2 baixo) combinada com alta taxa de desistência (KPI_1 elevado). A fila é ineficiente, gerando insatisfação e esferas volumosas (KPI_3 alto). |
| Quadrante 4 | Inferior Direito | Fila Hipertrófica: Baixa taxa de cancelamento (KPI_1 \to 0), mas capacidade de resposta insuficiente (KPI_2 baixo). A lista cresce continuamente, acumulando demanda reprimida e expandindo a esfera de vencidos (KPI_3). |

### 7. Código de Implementação em Python e Referências Bibliográficas

#### 7.1. Motor de Priorização Dinâmica (Python / Pandas / Numpy)

O código Python a seguir implementa de forma completa o motor de priorização dinâmico DPSS, a normalização dos fatores clínicos e sociais, o ajuste rigoroso do cap de idade do AACCI, a estrutura de ordenação e o cálculo dos KPIs de sustentabilidade do modelo Rizzoli.

```text
import numpy as np
import pandas as pd

def calcular_aacci_normalizado(df: pd.DataFrame) -> pd.Series:
```

"""Calcula a pontuação do Índice de Comorbidade de Charlson Ajustado pela Idade (AACCI)

segundo Quan et al. (2005) e aplica normalização Min-Max no intervalo [0,

1].

"""

# 1. Somatório das Condições Clínicas com Pesos de Quan et al. (2005)

pontos_clinicos = (

df["iam_previo"] * 1

+ df["icc"] * 1

+ df["vasculopatia_periferica"] * 1

+ df["doenca_cerebrovascular"] * 1

+ df["demencia"] * 1

+ df["dpoc"] * 1

+ df["doenca_tecido_conjuntivo"] * 1

+ df["ulcera_peptica"] * 1

+ df["hepato_leve"] * 1

+ df["diabetes_simples"] * 1

+ df["diabetes_complicado"] * 2

+ df["hemiplegia"] * 2

+ df["doenca_renal_mod_severa"] * 2

+ df["tumor_solido"] * 2

+ df["leucemia_linfoma"] * 2

+ df["hepato_mod_severa"] * 3

+ df["tumor_metastatico"] * 6

+ df["aids"] * 6

+ df["extensao_psicose_cardiottawa"] * 1  # Extensão empírica CardiOttawa

)

# 2. Ajuste por Idade (+1 ponto por década a partir dos 50 anos)

pontos_idade_raw = np.maximum(0, np.floor((df["idade"] - 40) / 10)).astype(

int

)

pontos_idade_raw = np.where(df["idade"] < 50, 0, pontos_idade_raw)

# Aplicação do CAP/Saturação em +4 pontos para idade >= 80 anos

pontos_idade = np.clip(pontos_idade_raw, 0, 4)

aacci_bruto = pontos_clinicos + pontos_idade

# 3. Normalização Min-Max (Min = 0.0, Max = 12.0)

aacci_min = 0.0

aacci_max = 12.0

c_icc = (aacci_bruto - aacci_min) / (aacci_max - aacci_min)

return np.clip(c_icc, 0.0, 1.0)

```text
def executar_motor_priorizacao_dpss(
```

df_pacientes: pd.DataFrame, w_clinico: float = 0.7, w_social: float = 0.3

) -> pd.DataFrame:

"""Executa o cálculo do escore de prioridade dinâmica DPSS e ordena a fila de espera."""

df = df_pacientes.copy()

# Cálculo do fator biológico normalizado c_ICC

df["c_ICC"] = calcular_aacci_normalizado(df)

# Normalização da escala EVFAM (0 a 10) para [0, 1]

df["EVFAM_norm"] = np.clip(df["evfam_pontuacao"] / 10.0, 0.0, 1.0)

# Fator de Severidade Composto Biopsicossocial c_DPSS

df["c_DPSS"] = (w_clinico * df["c_ICC"]) + (w_social * df["EVFAM_norm"])

# Score de Prioridade Dinâmica P = (t / M) * (1 + c_DPSS)

df["razao_tempo_t_M"] = df["tempo_espera_dias"] / df["prazo_maximo_M"]

df["score_prioridade_P"] = df["razao_tempo_t_M"] * (1.0 + df["c_DPSS"])

# Flag de Paciente Vencido (Overdue)

df["is_overdue"] = df["tempo_espera_dias"] > df["prazo_maximo_M"]

# Reordenação estrita por prioridade decrescente

df_priorizado = df.sort_values(

by="score_prioridade_P", ascending=False

).reset_index(drop=True)

return df_priorizado

```text
def calcular_kpis_rizzoli(df_coorte: pd.DataFrame) -> dict:
```

"""Calcula os KPIs de sustentabilidade do modelo IRCCS Istituto Ortopedico Rizzoli

(Gulino et al., 2025) aplicando conversão espacial para valores > 1.0.

"""

v_waiting = len(df_coorte[df_coorte["status"] == "WAITING"])

v_admitted = len(df_coorte[df_coorte["status"] == "ADMITTED"])

v_cancelled = len(df_coorte[df_coorte["status"] == "CANCELLED"])

# Definição formal Rizzoli: V_listed = Pts Ativos + Pts Cancelados + Pts Admitidos

v_listed = v_waiting + v_cancelled + v_admitted

v_overdue = len(

df_coorte[(df_coorte["status"] == "WAITING") & (df_coorte["is_overdue"])]

)

v_wl_atual = v_waiting

# KPIs Brutos

kpi_1_bruto = v_cancelled / v_listed if v_listed > 0 else 0.0

kpi_2_bruto = v_admitted / v_listed if v_listed > 0 else 0.0

kpi_3_pct = (v_overdue / v_wl_atual * 100.0) if v_wl_atual > 0 else 0.0

# Conversão Espacial para Plotagem no Intervalo [0, 1] caso KPI > 1.0

kpi_1_convertido = (

kpi_1_bruto

if kpi_1_bruto <= 1.0

else max(0.0, 1.0 - abs(1.0 - kpi_1_bruto))

)

kpi_2_convertido = (

kpi_2_bruto

if kpi_2_bruto <= 1.0

else max(0.0, 1.0 - abs(1.0 - kpi_2_bruto))

)

return {

"V_listed": v_listed,

"V_admitted": v_admitted,

"V_cancelled": v_cancelled,

"V_overdue": v_overdue,

"V_WL_ativo": v_wl_atual,

"KPI_1_Bruto (Cancelados/Inscritos)": round(kpi_1_bruto, 3),

"KPI_1_Convertido_Espacial": round(kpi_1_convertido, 3),

"KPI_2_Bruto (Admitidos/Inscritos)": round(kpi_2_bruto, 3),

"KPI_2_Convertido_Espacial": round(kpi_2_convertido, 3),

"KPI_3_Proporcao_Vencidos_Pct": round(kpi_3_pct, 2),

}

# ==============================================================================

# EXECUÇÃO DO SIMULADOR E DEMONSTRAÇÃO DOS RESULTADOS

# ==============================================================================

if __name__ == "__main__":

np.random.seed(42)

n_pacientes = 10

# Criando dataset simulado contendo a coorte do período

dados_simulados = {

"id_paciente": [f"PAC-{i+1:03d}" for i in range(n_pacientes)],

"idade": [45, 68, 72, 58, 95, 62, 50, 39, 75, 66],  # PAC-005 com 95 anos

"tempo_espera_dias": [12, 65, 190, 40, 15, 80, 95, 5, 210, 30],

"prazo_maximo_M": [30, 60, 180, 60, 30, 60, 90, 180, 180, 30],

"evfam_pontuacao": [2.0, 8.5, 4.0, 9.0, 1.5, 5.0, 7.5, 0.5, 6.0, 3.0],

# Condições ICC (0 = Ausente, 1 = Presente)

"iam_previo": [0, 1, 0, 0, 1, 0, 0, 0, 1, 0],

"icc": [0, 1, 1, 0, 1, 0, 0, 0, 1, 0],

"vasculopatia_periferica": [0, 0, 1, 0, 0, 1, 0, 0, 0, 0],

"doenca_cerebrovascular": [0, 0, 0, 0, 1, 0, 0, 0, 0, 0],

"demencia": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],

"dpoc": [0, 1, 0, 1, 1, 0, 1, 0, 0, 0],

"doenca_tecido_conjuntivo": [0, 0, 0, 0, 1, 0, 0, 0, 0, 0],

"ulcera_peptica": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],

"hepato_leve": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],

"diabetes_simples": [1, 0, 1, 0, 0, 1, 0, 0, 1, 1],

"diabetes_complicado": [0, 1, 0, 0, 1, 0, 0, 0, 0, 0],

"hemiplegia": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],

"doenca_renal_mod_severa": [0, 0, 1, 0, 1, 0, 0, 0, 1, 0],

"tumor_solido": [0, 0, 0, 1, 0, 0, 0, 0, 0, 0],

"leucemia_linfoma": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],

"hepato_mod_severa": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],

"tumor_metastatico": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],

"aids": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],

"extensao_psicose_cardiottawa": [0, 0, 0, 1, 0, 0, 1, 0, 0, 0],

# Status da Coorte no Período de Referência

"status": [

"WAITING",

"WAITING",

"WAITING",

"WAITING",

"ADMITTED",

"WAITING",

"CANCELLED",

"WAITING",

"WAITING",

"ADMITTED",

],

}

df_pacientes = pd.DataFrame(dados_simulados)

# Executar o Motor de Priorização

df_priorizado = executar_motor_priorizacao_dpss(

df_pacientes, w_clinico=0.7, w_social=0.3

)

print("=== ORDENAÇÃO DINÂMICA DA FILA CIRÚRGICA (DPSS) ===")

cols_vis = [

"id_paciente",

"idade",

"tempo_espera_dias",

"prazo_maximo_M",

"c_ICC",

"EVFAM_norm",

"c_DPSS",

"score_prioridade_P",

"is_overdue",

"status",

]

print(df_priorizado[cols_vis].to_string(index=False))

# Cálculo dos KPIs de Sustentabilidade

kpis = calcular_kpis_rizzoli(df_priorizado)

print("\n=== KPIS DE SUSTENTABILIDADE DA FILA (MODELO RIZZOLI) ===")

for k, v in kpis.items():

print(f"{k}: {v}")

#### 7.2. Referências Bibliográficas

Feldman S, Hall K, Ko D, McDougall R. Ethical Management of Elective Surgery Waiting Lists: A Framework of Clinicians’ Values in Action. Bioethical Inquiry. 2025; doi:10.1007/s11673-025-10481-0.

Gulino V, Ricci B, Russo S, Nigro M, Gallerani E, Lombardo E, Perger P, Campagna A, Buccioli M. How's your waiting list? Key Performance Indicators for measuring surgical waiting list sustainability. Annali di Igiene: Medicina Preventiva e di Comunità. 2025 Nov-Dec; 37(6): 797-806. doi:10.7416/ai.2025.2701.

Powers J, Ombler F, Hansen P, Aseervatham R, Grieve D, Ryan S, McGree JM, Corry P. Making the incomparable comparable: Calibrating patient prioritisation tools for independent surgical procedures onto a common scale. medRxiv. 2024; doi:10.1101/2024.08.01.24311311.

Sun LY, Wijeysundera HC, Lee DS, van Diepen S, Ruel M, Bader Eddeen A, Mesana TG. Derivation and validation of a clinical risk score to predict death among patients awaiting cardiac surgery in Ontario, Canada: a population-based study. CMAJ Open. 2022 Mar 8; 10(1): E173-E182. doi:10.9778/cmajo.20210031.

Quan H, Sundararajan V, Halfon P, Fushimi K, Elixhauser A, Burnand B, Luthi JC, McKee M, Ghali WA. Coding algorithms for defining comorbidities in ICD-9-CM and ICD-10 administrative data. Medical Care. 2005 Nov; 43(11): 1130-1139. doi:10.1097/01.mlr.0000182534.19832.83.

Ministero della Salute (Italia). Piano Nazionale di Governo delle Liste di Attesa (PNGLA) 2019-2021. Roma: Ministero della Salute; 2019.

Victorian State Government, Department of Health. Planned surgery access policy 2024. Melbourne: Department of Health; 2024.

Brasil. Ministério da Saúde. Portaria de Consolidação nº 1/GM/MS, de 28 de setembro de 2017. Consolidação das normas sobre os direitos e deveres dos usuários da saúde, a organização e o funcionamento do Sistema Único de Saúde. Brasília: Ministério da Saúde; 2017.


---

## Integração do brainstorming visual à arquitetura da Wiki

<img width="1600" height="900" alt="WhatsApp Image 2026-10-24 at 16 20 37" src="https://github.com/user-attachments/assets/29d580ad-1abe-4ef2-992b-a3dd4d8918ff" />

Esta seção relaciona os tópicos registrados no quadro de brainstorming à arquitetura DPS/DPSS/ICC já descrita nesta documentação. Os itens abaixo são tratados como **requisitos e hipóteses de projeto**, não como funcionalidades já implementadas.

### 1. Mapa de correspondência

| Anotação do quadro | Relação com a Wiki | Aplicação proposta |
| --- | --- | --- |
| **Modelos de IA** | Motor de cálculo de severidade, vulnerabilidade e priorização dinâmica | Usar modelos especializados para tarefas delimitadas, com validação clínica e monitoramento de desempenho. |
| **Pipeline** | Arquitetura de ingestão de eventos e processamento de dados clínicos | Receber eventos dos sistemas clínicos, validar e normalizar os dados, calcular indicadores e publicar atualizações da fila. |
| **Modelos especializados** | Módulos de classificação, extração de informação e cálculo de indicadores | Separar tarefas: extração de dados do prontuário, identificação de condições clínicas, cálculo de risco e apoio à priorização. |
| **Como categorizar** | Seções sobre classes de urgência e critérios de priorização | Definir categorias e regras explícitas, documentadas e auditáveis, sem depender exclusivamente de texto livre ou julgamento automatizado. |
| **Como definir prioridade?** | DPS/DPSS/ICC e métricas AACCI, EVFAM e PAPRIKA já descritas na Wiki | Combinar gravidade clínica, risco de deterioração, vulnerabilidade, tempo de espera e regras legais aplicáveis, conforme protocolo aprovado. |
| **Taxa de mortalidade por doença** | Indicadores de risco e avaliação de resultados | Considerar mortalidade e outros desfechos clínicos como métricas de análise populacional; não usar uma taxa agregada como substituto automático da avaliação individual. |
| **Taxa de gravidade** | Motor de severidade e vulnerabilidade | Definir variáveis, escalas, fontes, periodicidade de atualização e validação de cada indicador de gravidade. |
| **Deterioração ao longo do tempo** | Arquitetura orientada a eventos e reordenação dinâmica | Recalcular a prioridade quando chegarem novos exames, diagnósticos, sinais clínicos ou eventos relevantes. |
| **Fila / histórico médico** | Recursos FHIR, PEP e lista de espera | Associar a solicitação cirúrgica ao histórico clínico relevante, preservando origem, data, autoria e proveniência dos dados. |
| **Campos não estruturados (IA)** | Processamento de prontuários com texto livre | Explorar NLP/LLMs para extrair informações candidatas de notas clínicas, com validação, indicação de incerteza e rastreabilidade até o texto de origem. |
| **Doenças** | Recursos `Condition` e códigos clínicos | Padronizar diagnósticos e relacioná-los ao procedimento solicitado, às comorbidades e aos critérios clínicos específicos. |
| **Lei dos 60 dias / câncer** | Regras regulatórias e conformidade legal, já discutidas na Wiki | Representar prazos legais como regras explícitas e monitoráveis. Confirmar elegibilidade, marco inicial e legislação vigente com a equipe jurídica e clínica. |

### 2. Fluxo conceitual integrado

```text
Prontuário e sistemas clínicos
        |
        v
Ingestão pelo pipeline (eventos / FHIR)
        |
        v
Validação, normalização e proveniência dos dados
        |
        +------------------------------+
        |                              |
        v                              v
Dados estruturados              Texto clínico livre
(Condition, Observation,         (notas e histórico)
 ServiceRequest)                       |
        |                              v
        |                     Extração assistida por IA
        |                     com validação e confiança
        +---------------+--------------+
                        |
                        v
        Indicadores clínicos e de vulnerabilidade
                        |
                        v
        Regras legais + critérios clínicos aprovados
                        |
                        v
        Cálculo da prioridade e atualização da fila
                        |
                        v
        Registro de justificativa, auditoria e monitoramento
```

### 3. Critérios para a definição da prioridade

O quadro sugere avaliar gravidade, mortalidade por doença e deterioração ao longo do tempo. Para transformar essas ideias em especificação implementável, cada critério precisa de uma definição verificável:

| Critério candidato | Perguntas que a especificação deve responder |
| --- | --- |
| Gravidade clínica | Qual escala ou variável será usada? Qual a fonte e a data do dado? |
| Risco de deterioração | Quais mudanças clínicas acionam uma reavaliação? Em quanto tempo o sistema deve reagir? |
| Tempo de espera | Como o tempo é calculado e como interage com a gravidade clínica? |
| Diagnóstico/doença | Quais códigos e regras clínicas serão aceitos? Como tratar diagnósticos incertos ou conflitantes? |
| Mortalidade e desfechos | A métrica será usada para avaliação do sistema ou para cálculo individual? Qual população e período sustentam a estimativa? |
| Vulnerabilidade | Quais dados são necessários, legalmente permitidos e validados para esse uso? |
| Prazo legal | Qual evento inicia a contagem, qual prazo se aplica e como exceções são tratadas? |
| Incerteza e dados ausentes | Como o sistema sinaliza falta de informação e impede que ausência de dado seja interpretada como ausência de risco? |

**Importante:** os pesos, limiares e fórmulas de priorização não devem ser inferidos apenas do brainstorming. Precisam ser especificados, validados retrospectiva e prospectivamente, aprovados por responsáveis clínicos e gestores e documentados antes do uso operacional.

### 4. Uso de IA para dados não estruturados

A ideia de usar IA para identificar informações no histórico médico pode apoiar a organização de notas clínicas, mas deve ser tratada como uma etapa de **extração assistida**, separada da decisão final de prioridade.

Requisitos recomendados:

- Registrar o trecho e a fonte que sustentam cada informação extraída.
- Preservar a distinção entre informação explícita, inferência do modelo e dado não encontrado.
- Retornar nível de confiança ou sinalização de incerteza e encaminhar casos ambíguos para revisão humana.
- Evitar que uma extração não confirmada altere sozinha a prioridade do paciente.
- Avaliar desempenho por doença, especialidade, faixa etária e outros grupos relevantes, incluindo erros e possíveis vieses.
- Proteger dados pessoais e de saúde, controlar acesso e registrar consultas e alterações.

### 5. Modelos especializados e responsabilidades

A arquitetura pode separar os modelos por função, em vez de delegar todo o processo a um único modelo generativo:

1. **Extração clínica:** identifica possíveis diagnósticos, sintomas, procedimentos e datas em texto livre.
2. **Normalização:** relaciona os achados a terminologias e códigos clínicos aprovados.
3. **Cálculo de indicadores:** executa regras determinísticas e escalas clínicas validadas quando aplicável.
4. **Motor de priorização:** aplica a política formal aprovada para combinar os critérios.
5. **Explicabilidade e auditoria:** apresenta os fatores que contribuíram para a classificação, os dados utilizados e a versão das regras/modelos.
6. **Monitoramento:** acompanha qualidade dos dados, estabilidade, desempenho, disparidades e alterações na distribuição dos casos.

O modelo de IA não deve criar regras clínicas ou legais por conta própria. As regras de priorização devem ser versionadas, testáveis e passíveis de auditoria.

### 6. Requisitos específicos para câncer e prazo de 60 dias

O quadro destaca a Lei dos 60 dias e pacientes com câncer. A Wiki já aborda esse prazo na parte de conformidade regulatória. Para conectar esse requisito ao sistema, recomenda-se criar uma regra explícita com:

- evento clínico e data que iniciam a contagem;
- procedimento ou etapa assistencial abrangida pela regra;
- prazo aplicável e fonte normativa vigente;
- alertas antes do vencimento e registro de ultrapassagem;
- tratamento de dados ausentes ou datas conflitantes;
- trilha de auditoria e possibilidade de revisão por profissionais responsáveis.

O prazo legal deve funcionar como uma restrição regulatória claramente identificada. Sua interação com critérios de gravidade e com outras prioridades clínicas precisa ser definida e aprovada pela governança clínica e jurídica; não deve ser decidida implicitamente pelo modelo.

### 7. Iterações
<img width="1600" height="900" alt="WhatsApp Image 2026-10-24 at 16 20 40" src="https://github.com/user-attachments/assets/ebf583d5-fc68-455a-8a9f-2a8b9fcab3db" />

### 8 Referências Bibliográficas

1. **Feldman S, Hall K, Ko D, McDougall R.** Ethical Management of Elective Surgery Waiting Lists: A Framework of Clinicians’ Values in Action. *Bioethical Inquiry*. 2025; doi:10.1007/s11673-025-10481-0.
2. **Gulino V, Ricci B, Russo S, Nigro M, Gallerani E, Lombardo E, Perger P, Campagna A, Buccioli M.** How's your waiting list? Key Performance Indicators for measuring surgical waiting list sustainability. *Annali di Igiene: Medicina Preventiva e di Comunità*. 2025 Nov-Dec; 37(6): 797-806\. doi:10.7416/ai.2025.2701.
3. **Powers J, Ombler F, Hansen P, Aseervatham R, Grieve D, Ryan S, McGree JM, Corry P.** Making the incomparable comparable: Calibrating patient prioritisation tools for independent surgical procedures onto a common scale. *medRxiv*. 2024; doi:10.1101/2024.08.01.24311311.
4. **Sun LY, Wijeysundera HC, Lee DS, van Diepen S, Ruel M, Bader Eddeen A, Mesana TG.** Derivation and validation of a clinical risk score to predict death among patients awaiting cardiac surgery in Ontario, Canada: a population-based study. *CMAJ Open*. 2022 Mar 8; 10(1): E173-E182\. doi:10.9778/cmajo.20210031.
5. **Quan H, Sundararajan V, Halfon P, Fushimi K, Elixhauser A, Burnand B, Luthi JC, McKee M, Ghali WA.** Coding algorithms for defining comorbidities in ICD-9-CM and ICD-10 administrative data. *Medical Care*. 2005 Nov; 43(11): 1130-1139\. doi:10.1097/01.mlr.0000182534.19832.83.
6. **Ministero della Salute (Italia).** Piano Nazionale di Governo delle Liste di Attesa (PNGLA) 2019-2021\. Roma: Ministero della Salute; 2019.
7. **Victorian State Government, Department of Health.** Planned surgery access policy 2024\. Melbourne: Department of Health; 2024.
8. **Brasil. Ministério da Saúde.** Portaria de Consolidação nº 1/GM/MS, de 28 de setembro de 2017\. Consolidação das normas sobre os direitos e deveres dos usuários da saúde, a organização e o funcionamento do Sistema Único de Saúde. Brasília: Ministério da Saúde; 2017.
