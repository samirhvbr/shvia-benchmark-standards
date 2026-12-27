# Scientific Handbook do SHVIA Benchmark

> **Status:** `PROPOSED` · Minuta em português do Brasil · 27/12/2026 · Revisão `0.4.0-H3` · Etapa 0.4
>
> Sem vigência. Todos os procedimentos, limiares de decisão e selos abaixo são propostas para revisão. Nenhum estudo, parecer, selo ou aprovação é anunciado por este documento.

## Sumário

- [Histórico](#histórico) e [H1. Do mandato à decisão](#h1-do-mandato-à-decisão)
- [H2. Desenho e coleta](#h2-desenho-e-coleta) e [H3. Análise e métricas](#h3-análise-e-métricas)
- [H4. Reprodução e disponibilidade](#h4-reprodução-e-disponibilidade) e [H5. Ambiente e distribuição](#h5-ambiente-e-distribuição)
- [H6. Publicação e classificação](#h6-publicação-e-classificação) e [H7. Selos do projeto](#h7-selos-do-projeto)
- [H8. Contestação e correção](#h8-contestação-e-correção) e [H9. Fontes e alcance](#h9-fontes-e-alcance)
- Modelos de [A. Protocolo](#a-protocolo), [B. Inventário](#b-inventário), [C. Registro individual](#c-registro-individual), [D. Relatório](#d-relatório), [E. Parecer independente](#e-parecer-independente) e [F. Errata](#f-errata)
- [G. Exemplo de recálculo](#g-exemplo-de-recálculo) e [H. Matriz de rastreabilidade](#h-matriz-de-rastreabilidade)

## Histórico

| Revisão | Data | Registro |
|---|---|---|
| `0.1.0-H1` | 27/12/2026 | Primeira proposta operacional, vinculada à [Constituição](CONSTITUTION.md) `0.1.0-C1`. Exemplo construído à mão, sem execução de avaliação. |
| `0.2.0-H2` | 27/12/2026 | Proposta vinculada à [Constituição](CONSTITUTION.md) `0.2.0-C2`. Consolidação de três pareceres sobre a primeira revisão. Novos controles, modelos e exemplos fictícios. |
| `0.4.0-H3` | 27/12/2026 | Com a [Constituição](CONSTITUTION.md) `0.4.0-C3`, explicita o início em H1–H2 e a cobrança em H6.4. Define a prioridade do gabarito na acurácia e separa as coberturas. Ver G.6. |

## H1. Do mandato à decisão

### H1.1. Abrir o registro

A unidade de auditoria é **uma alegação em uma revisão de um estudo**. Por exemplo, “a configuração A teve maior acurácia que B nestes casos” e “A tem vantagem prática na população de suporte” exigem decisões distintas. O autor atribui identificadores permanentes ao estudo, protocolo, configuração, caso, rodada, tentativa, conjunto de dados, análise, alegação e publicação. Nenhum identificador retirado é reaproveitado.

Para uma proposta oficial, o editor científico aplica C01–C04 antes de autorizar a coleta. Abre ficha pública com mandato, finalidade defensiva ou de qualidade, modalidade, origem, revisões aplicáveis, cronograma, responsáveis, substitutos, interesses e fontes de recursos. Se o trabalho for privado, mantém o registro privado separado, sem recolher chave, entradas ou resultados para o acervo oficial. O publicador não inclui registros privados na lista de estudos oficiais. Pode-se registrar uma pergunta nova sem transportar as observações privadas para o estudo oficial.

**Composição (C02–C03).** O ato inicial de D1 identifica quem conferiu a habilitação do titular e dos substitutos, com mandatos, competências, vigência e aceites. Antes do caso, publicar a ordem de chamada por função. O titular habilitado convoca a primeira pessoa apta nessa ordem e mantém a tabela de pessoas por função. Registra designante, candidaturas, vínculos, financiadores, recusas, impedimentos, substituições e motivos. Uma parte não escolhe quem julgará o caso. Na hipótese de C03, o primeiro substituto independente de mandato prévio assume as funções do titular, inclusive a designação. Se a impugnação também o alcançar, seguir a ordem registrada. Sem instância habilitada, documentar o bloqueio.

O editor confronta as declarações com a autoria do produto, as relações de subordinação, os créditos e os termos de financiamento. Seu substituto habilitado verifica as do editor. Se assumir a função, o substituto tem suas declarações examinadas por outro desimpedido na ordem de chamada. A cada ato, vincular por pessoa a declaração inicial, a confirmação ou atualização datada, ainda que negativa ou sem mudança, e a decisão de impedimento ou substituição. Publicar os elementos pertinentes sem contatos pessoais. Sem declaração ou conferência, bloquear a atuação. Uma omissão material exige afastamento, reabertura dos atos afetados e aplicação de C08 se houver publicação. Registrar também pressões e respostas conforme H6.4.

Aplicar os impedimentos aos três participantes do julgamento humano de H2.2, inclusive nos vínculos com patrocinador e concorrente. Se houver produto próprio ou vinculado, mesmo sem liderar, documentar para cada função externa de C03 a origem do mandato, a seleção, o financiamento e a autonomia para publicar dissenso. Ao descobrir impedimento, preservar a trilha, substituir a pessoa, repetir os votos e decisões comprometidos em condições independentes e refazer as contas de H6. Acionar H8 para impugnações e correções.

**Acesso (C09).** O publicador anexa à ficha o ato de D2, canais, responsáveis, contingência e recibos de testes datados. Demonstrar com material fictício a recepção comum e reservada, o protocolo, a notificação, a contingência, a substituição e o encaminhamento até julgador habilitado. Publicar o percurso, as falhas, a solução, a data-limite de novo teste fixada em D2 e apenas evidências seguras. Repetir após mudança ou falha. Um endereço isolado ou teste vencido não comprova acesso. A indisponibilidade posterior segue H8.1.

### H1.2. Registrar as passagens de etapa

Em cada passagem, conservar identificador da decisão, entradas e respectivas versões, pessoa responsável, data e hora UTC, evidência, ressalvas e estado. Use `autorizada`, `devolvida`, `recusada` ou `suspensa` com motivo. Uma devolução pede correção identificada. A nova decisão aponta para a anterior.

| Passagem | Quem decide | Condição verificável |
|---|---|---|
| Admissão | Editor científico | Ficha de H1.1, origem oficial, composição habilitada, objeto no escopo e prova vigente de D2 |
| Início | Editor científico | Antes da primeira tentativa e de qualquer observação oficial, conferir admissão ainda válida, protocolo A registrado, seleção inicial de configurações, inventário B, controles de H5 e parecer prévio E. Registrar autorização expressa por ID |
| Fechamento | Autor e curador | Data de corte e conciliação de teto, gatilhos datados, reservas não ativadas, rodadas devidas, registros C, ausências e desvios |
| Mérito | Editor científico | Relatório D, parecer E sobre o pacote público, resposta do autor e decisão individual sobre cada alegação e posição |
| Divulgação | Publicador | Correspondência com o ato, acesso comprovado de D2, custódia autorizada de D3, permissões e versão conferida conforme H6 |
| Revisão posterior | Editor científico ou julgador em recurso | Processo de H8, com registro F se houver correção ou retirada |

Se faltar uma condição, registrar a pendência e bloquear a passagem. O estado público de um estudo iniciado e os motivos de interrupção continuam disponíveis. Decidir sobre uma alegação não apaga as demais, inclusive as rejeitadas.

### H1.3. Conferir as regras aplicáveis

Antes do registro, o editor anexa a tabela de correspondência entre artigos, seções e cláusulas do protocolo, as versões, o ato de aprovação, a vigência e a regra de transição (C11–C12). Se uma edição estiver apenas proposta, não pode servir de fundamento para um estudo oficial. A falta de tabela bloqueia a passagem até regularização. Registrar o conflito, a cláusula prevalente, o fundamento e o efeito. Se a incompatibilidade mudar a medição ou a decisão, interromper a aplicação afetada e remeter a C12.

Para alterar um instrumento, o titular reúne em processo distinto a minuta identificada, a versão anterior, a comparação por identificador, o impacto nos estudos em curso, o prazo público de consulta, as manifestações, as respostas e os atos de C12.

Conferir a composição desde a investidura inicial (D1, C03, C12). Se o titular for editor ou redator, o substituto independente de mandato prévio exerce a função institucional, inclusive na ratificação. Preservar no processo a tabela de pessoas por função, o parecer E, a decisão científica e os atos de ratificação. O revisor de equivalência registra em relatório próprio o cotejo dos textos finais por artigo e seção, incluindo números, modalidades verbais e diferenças. O publicador registra vigência, sucessão e arquivos históricos. Uma mudança de significado volta à deliberação. As escolhas institucionais [D1 a D4](CONSTITUTION.md#decisões-institucionais-pendentes) continuam abertas.

## H2. Desenho e coleta

Aplicação de C01–C05 e C07. O autor responde pelo plano e pelos registros. O curador verifica a origem dos casos. O revisor independente confronta o plano datado com a coleta e aponta quais alegações os desvios comprometem.

### H2.1. Registro prévio e encerramento

Antes da autorização de início, da primeira tentativa e de qualquer observação oficial, mesmo em estudo apenas descritivo ou se a primeira tentativa não produzir saída, o autor deposita uma versão datada e imutável do protocolo, com identificador, resumo de integridade e evidência pública de anterioridade. Se a divulgação antecipada dos casos comprometer a avaliação, publica o plano e o compromisso de integridade de um manifesto lacrado. O curador documenta a custódia e a abertura, permitindo conferir a correspondência ao publicar.

1. Declare a pergunta, a população e o período de interesse, a unidade de análise, o parâmetro a estimar e o comparador. Especifique a hipótese nula, a alternativa, a direção de benefício, um desfecho principal e a menor diferença que mudaria uma decisão de uso. Para finalidade exclusivamente descritiva, indique o conjunto a descrever e dispense hipóteses de teste com justificativa.
2. Delimite o universo das configurações consideradas, ainda que seja uma lista restrita. Registre em A a fonte datada, os critérios de convite, acesso e seleção e, por configuração, convites, ofertas de acesso e créditos, diferenças de condições, recusas, exclusões e exceções motivadas. O revisor concilia essa lista com a coorte de D e verifica se trocar apenas as marcas preserva a elegibilidade.
3. Fixe a seleção dos casos, os critérios de inclusão e exclusão, os blocos, a distribuição das configurações, os orçamentos, as repetições, a intervenção permitida, os limites de tempo e o tratamento de perdas. Deposite as fórmulas, pesos, contrastes, controle de multiplicidade, método de incerteza e análises de sensibilidade de H3. Empates seguem H6.3.
4. Defina o término por volume, data ou limite de recursos, com prioridade entre condições, critérios de interrupção, pausa e retomada e destino de coletas incompletas. Se o efeito observado orientar decisões intermediárias, fixe momentos, limites e controle sequencial de erro. Justifique o estimador e a cobertura do intervalo sob a regra de parada. Sem esse plano, não prolongue nem encerre a coleta em função da vantagem observada.

**Plano efetivo.** No manifesto, identifique todas as rodadas até o teto, inclusive as de reserva. Declare o alvo, as rodadas obrigatórias e, por etapa condicional, o gatilho comum aos braços comparados, a fonte da verificação, o instante de decisão e os IDs que se tornam devidos. Registre antes de abrir ou dispensar a etapa o responsável, a hora UTC, os dados disponíveis e a prova da decisão. Falta de prova impede validar o fechamento.

Rodadas obrigatórias ou já ativadas continuam devidas mesmo se faltar orçamento. Reservas comprovadamente não ativadas ficam fora dos denominadores. Informe o máximo, o alvo alcançado e como a ativação afeta a seleção e a inferência. Por exemplo, com quatro pares obrigatórios e quatro condicionais dispensados pelo gatilho, contam-se quatro rodadas por braço, se houver uma por caso. Se os oito pares eram obrigatórios e quatro ficaram sem tentativa, esses quatro contam como ausências em cada braço.

Registre os dados já vistos e separe o piloto dos casos confirmatórios. Toda emenda preserva a versão anterior, a motivação, a data, quem decidiu e o que já conhecia. Relate todos os desfechos previstos, inclusive os indisponíveis. Identifique como exploratória qualquer escolha fora do plano motivada pelos resultados, inclusive a seleção de um subconjunto. Sua confirmação exige novo registro e dados independentes.

### H2.2. Casos, população e gabarito

O curador mantém um inventário por caso com origem, data, permissão de uso, transformações, versão, idioma, classe, grupo de dependência e destino. Mostra as contagens desde a população acessível até a análise, com motivo para cada exclusão. Compara a cobertura por estrato com uma referência identificada da população. Se faltarem estratos, referência ou justificativa da amostragem, restrinja a conclusão aos casos observados. Qualquer extrapolação exige pressupostos explícitos e avaliação de viés.

- Agrupe duplicatas, derivações do mesmo incidente e variantes do mesmo texto antes de separar desenvolvimento, piloto e avaliação. Registre o critério de semelhança e as decisões limítrofes. Cruze grupo e estrato antes de escolher a análise (H3.3).
- Confronte datas de divulgação e históricos públicos de treinamento, ajuste, demonstrações, recuperação de contexto e uso anterior no benchmark. Classifique a exposição por configuração e caso como documentada, possível, desconhecida ou improvável, com evidência. A falta de informação do fornecedor mantém a incerteza. Defina previamente o conjunto comum elegível e repita a análise sem os casos suspeitos, quando viável. Se a conclusão depender deles, retire a alegação de generalização para casos inéditos. A inviabilidade desse teste não comprova ineditismo.
- Para gabarito determinístico, publique regra, versão e exemplos de fronteira com resultados esperados. Congele todo gabarito que independa das respostas antes de examiná-las. Sempre que houver julgamento, fixe antes da coleta a rubrica, o que cada avaliador pode ver, a regra de consolidação e o tratamento da ambiguidade.

**Julgamento humano.** Aplique C02–C03 e H1.1 aos dois avaliadores e ao terceiro que arbitra divergências. Exija três pessoas distintas, competentes, independentes entre si e dos interessados, inclusive patrocinador e concorrentes. Para produto próprio ou vinculado, os três devem ser externos ao projeto e à cadeia de interesse. Quem desenvolveu o produto fica impedido qualquer que seja a marca. Vincule a cada voto a declaração vigente e a decisão sobre impedimentos.

1. O curador oculta identidades, indícios de origem e resultados comparativos até o fechamento dos julgamentos. Sorteia a ordem de apresentação quando ela puder influir. Os dois primeiros avaliadores votam separadamente, sem ver o voto alheio. Preserve os votos e cruze as categorias em uma tabela de contagens.
2. Em cada divergência, o árbitro registra primeiro um voto independente. Só então pode consultar os votos anteriores e as razões sem indicação de autoria. Fundamente a arbitragem pela rubrica e aplique a regra de consolidação registrada. Registre versões, informações vistas, ordem, horários UTC dos acessos, votos, resolução e congelamento antes de revelar as identidades. Registre também quando e a quem foram reveladas.
3. Se o cegamento integral for impraticável, declare a limitação e os controles alternativos antes da coleta. Sem demonstração independente de proteção suficiente, bloqueie a classificação afetada. Impedimento ou revelação indevida exige substituir quem teve o voto comprometido, repetir às cegas o julgamento afetado e refazer as saídas dependentes, preservando a trilha anterior permitida. Após publicação, aplique H8.

**Julgamento automatizado.** Quando um sistema avaliar o mérito das respostas, fixe antes da coleta responsável, vínculos, versão, instruções, parâmetros, regra de conversão e critérios de aceitação, inclusive limites de erro. Esse julgamento não substitui as decisões pessoais de C03. Antes do uso, o revisor independente confronta o juiz com referências defensáveis fora da amostra, mede erros por classe e configuração pertinente e testa trocas de marca e ordem mantendo o conteúdo. Registre resultados, incerteza e decisão frente aos critérios. Justifique controles inaplicáveis. Repita a validação após mudanças relevantes (H5.1). Sem validação suficiente, retenha as conclusões e postos dependentes. Preserve entradas permitidas, decisões efetivas, falhas e sua conversão, de modo que H6 dispense nova consulta.

**Sensibilidade.** Mesmo após maioria ou arbitragem, documente cada alternativa e a evidência para descartá-la ou mantê-la. Aplique a regra prévia de ambiguidade igualmente aos comparados. Recalcule sob as combinações plausíveis que possam mudar a decisão, preservando as referências comuns entre braços, ou demonstre limites que cubram essas combinações. Publique a faixa, os empates e as inversões. Se a ordem ou o mérito mudar, condicione a conclusão e os postos ao cenário identificado, sem declarar vitória geral. Se nenhuma referência for defensável, prevalece a ausência de acurácia em todas as rodadas devidas do item em todos os braços, qualquer que seja a saída ou falha. Fixe essa prioridade no protocolo, antes da coleta. A perda do gabarito não autoriza excluir o item nem repetir a rodada. Correção posterior segue H8.

### H2.3. Objeto comparado e tamanho do estudo

A **aplicação** define a interface e o fluxo de uso. O **agente** escolhe ações, ferramentas e contexto. O **modelo** produz saídas sob uma versão e parâmetros de inferência. A **configuração** reúne esses componentes, instruções, dados auxiliares, permissões, orçamento e ambiente de H5. Identifique componentes ausentes ou opacos. A comparação usual vale para as configurações registradas e a janela observada.

Para atribuir efeito a um componente, varie apenas esse componente em condições comparáveis, controle estado residual e fatores externos, sorteie a ordem dentro de blocos e preserve o pareamento por caso. Registre a sequência sorteada, os blocos de tempo e a regra de alocação. Em desenho fatorial, registre os contrastes e estime interações antes de generalizar um efeito entre configurações. Mudanças simultâneas inseparáveis limitam a atribuição ao conjunto. Sem controle suficiente para comparar os próprios conjuntos, inclusive quando a mudança de serviço se confunde com a ordem, restrinja-se à descrição (H4.4).

Justifique separadamente o número de unidades independentes e o número de rodadas por caso. Para inferência, mostre como chegou ao tamanho escolhido a partir da precisão desejada ou do poder para detectar um efeito relevante. Forneça nível de confiança, variabilidade presumida e sua fonte, dependência, perdas previstas, ajuste por comparações e conta ou simulação reproduzível. Dimensione repetições pela variação dentro do caso ou pela precisão desejada para a consistência. Dez respostas ao mesmo chamado continuam representando um chamado. Chamados do mesmo incidente podem constituir um único grupo independente. Se o orçamento impuser o tamanho, informe a precisão alcançável e quais decisões ficam sem suporte.

### H2.4. Tentativas, reposições e desvios

O manifesto identifica cada rodada por caso e configuração. Cada tentativa, inclusive interrompida, ganha um identificador próprio e vínculo com a rodada e a tentativa anterior. Preserve em ordem o estado inicial, horários, entradas, saída original quando houver, consumo, eventos, término e decisão de inclusão, sob as salvaguardas de C07. Registre qualquer ajuda humana com autor, momento, conteúdo permitido, motivo e efeito. Ajuda não prevista impede alegar desempenho autônomo nas rodadas afetadas.

**Ordem de aplicação.** Primeiro determine a ativação e, se houver interrupção externa, o destino da tentativa conforme a regra prévia abaixo. Em seguida, para a acurácia, verifique a referência comum antes de atribuir qualquer zero ou um. Sem gabarito defensável, registre ausência sem tentativa ou após tentativa, conforme o registro de cada braço. Aplique as colunas de consistência e de recursos separadamente, ainda que a acurácia esteja ausente.

| Evento na rodada | Acurácia | Consistência nos casos repetidos | Custo e tempo |
|---|---|---|---|
| Reserva não ativada conforme H2.1 | Fora da base | Não forma pares | Fora da base |
| Classe válida e gabarito defensável | Um se correta, zero se errada, sem nova chance | Conta a classe, inclusive no erro | Somar o consumo |
| Classe válida sem gabarito defensável | Ausente após tentativa | Conta a classe se verificável | Somar o consumo |
| Abstenção, saída inválida, falha ou tempo limite atribuível ao sistema | Com gabarito defensável, zero. Sem ele, ausente após tentativa. Sem nova chance | Pares com essa rodada nunca concordam | Somar o consumo |
| Interrupção externa comprovada com reposição autorizada | Aplicar à reposição a linha do seu desfecho | Só a reposição ocupa a rodada | Incluir as duas tentativas |
| Causa incerta, interrupção externa sem reposição válida ou nova interrupção externa | Ausente após tentativa | Incompleta | Manter subtotais e cobertura |
| Rodada devida sem tentativa | Ausente sem tentativa | Incompleta | Registrar a lacuna sem imputar consumo |

Documente a saída ou evento terminal, limite, causa, regra aplicada e prova de cada lacuna. Só cabe uma reposição por rodada, se prevista e com registro independente da interrupção externa. Registre a decisão antes de examinar qualquer saída da rodada. Verifique o estado inicial equivalente (H5) antes de repor. Nunca escolha a melhor resposta. Em desvio material, registre quem decidiu, quando, evidência, casos e contrastes afetados, impacto e parecer. Preserve a análise prevista quando calculável e separe a reanálise.

O autor e o curador conciliam por caso e configuração o teto com as reservas não ativadas e as rodadas devidas. Para acurácia, dividem as devidas em pontuadas, ausentes sem tentativa e ausentes após tentativa. Identificam em separado todas as tentativas, inclusive substituídas ou fora do plano, e os recursos consumidos. O revisor verifica causas e desvios e rejeita duplicação de peso ou exclusão por desempenho.

## H3. Análise e métricas

Aplicação de C04–C06 e C08. O autor publica a conta por configuração e o revisor independente confere denominadores, inferências e limites de uso.

### H3.1. Base de cálculo

Em cada configuração, use o plano efetivo de H2.1. Conte em `N` os casos elegíveis com ao menos uma rodada devida. Para cada caso `i`, `Rᵢ ≥ 1` é o número de rodadas devidas, inclusive as ausentes. Assim, `M = Σᵢ Rᵢ` é o total devido. Com `N = 0`, não há estimativa. No restante de H3, “planejada” designa uma rodada devida. Cada caso tem o mesmo peso na qualidade, mesmo se o número de rodadas variar. Para outra população ponderada, registre a origem dos pesos positivos e calcule a média de casos `Σᵢ wᵢ qᵢ / Σᵢ wᵢ`, em que `qᵢ` é o valor por caso. Publique também o cálculo sem pesos.

Denominador zero torna a medida indefinida. Publique a reconciliação de H2.4 e a cobertura de cada métrica por caso e sistema. A cobertura de acurácia é a fração de rodadas devidas pontuadas, distinta da fração tentada e da cobertura dos recursos. Com lacunas na acurácia, inclusive por falta de gabarito, calcule dois extremos mantendo os denominadores, atribuindo zero a todas as ausentes e depois um a todas elas. Esses limites descrevem a perda de informação e não quantificam o erro amostral. Mostre resultados sobre casos completos apenas como sensibilidade. Sem cobertura integral na base da métrica, não publique para ela estimativa pontual oficial nem posição.

### H3.2. Medidas separadas

| Dimensão | Definição e unidade | Leitura e limite |
| --- | --- | --- |
| Qualidade por acurácia | Para o caso `i` e rodada `r`, com gabarito defensável, `xᵢᵣ = 1` se a classe coincide com o gabarito e `0` nos erros definidos em H2.4. Sem ele ou sem desfecho avaliável, use só os limites de H3.1. Com cobertura integral, `qᵢ = Σᵣ xᵢᵣ / Rᵢ`. Acurácia em % `A = 100 × Σᵢ qᵢ / N` | Maior é melhor. Com uma rodada por caso, `100 × acertos / N`. A média pode ocultar erros em classes raras. Mostre a tabela de contagens por classe real e prevista, com falhas separadas |
| Custo operacional | Na moeda e data de referência, `C = Σₐ cₐ / M` por rodada planejada. Para a tentativa `a`, `cₐ` soma quantidades vezes tarifas unitárias e parcelas fixas alocadas pela regra prévia | Menor indica menor despesa no cenário tarifário usado. Publique quantidades, tarifas, rateios, câmbio, descontos e créditos em separado. Diferencie preço estimado de valor pago |
| Tempo operacional | `T = Σₐ tₐ / M` segundos por rodada planejada. `tₐ` é o tempo decorrido do envio ao término ou interrupção, em relógio monotônico | Menor indica menos tempo acumulado por rodada. Exclui espera entre tentativas e soma intervalos paralelos. Não estima duração total do estudo nem latência de cauda |
| Consistência de classificação | Para cada caso com `Rᵢ ≥ 2`, divida os pares não ordenados de rodadas com a mesma classe válida por `Rᵢ × (Rᵢ − 1) / 2`. Multiplique a média dessas frações entre os casos com repetição por 100 | Maior indica maior concordância em %. Duas falhas não formam concordância. Erros idênticos podem ser consistentes. Com uma rodada em todos os casos, a métrica é indefinida |

**Consistência.** Informe por caso os pares devidos, avaliáveis e concordantes. Se faltar o desfecho necessário para formar os pares em qualquer caso repetido, a consistência oficial fica incompleta. Não reduza o denominador nem reordene pelo restante. Por exemplo, com A, A e uma ausência de causa incerta, dos três pares devidos, um concorda e dois ficam desconhecidos. Se a terceira rodada for uma falha do sistema comprovada, a fração passa a ser `1/3`. Compare a consistência apenas sobre o mesmo conjunto de casos repetidos, com regras de repetição comparáveis.

**Recursos.** Inclua todas as tentativas das rodadas devidas, até as substituídas. Publique por dimensão o total observado e quantas tentativas têm medição, quantas rodadas foram concluídas e quantas eram devidas. A falha terminal do sistema encerra a rodada. O plano fica incompleto se uma rodada devida ficar sem execução, sofrer interrupção externa sem reposição válida ou terminar sem resposta por causa incerta. Nesse caso, ou se faltar medição nessa dimensão, informe só subtotais e cobertura, sem imputar zero, estimar economia ou classificar por ela.

Conserve contagens inteiras, frações e valores de origem. Calcule diferenças, decisões e posições antes de arredondar. Exiba as quatro medidas com duas casas decimais, levando a metade exata ao último dígito par. Disponibilize os valores sem arredondamento de apresentação. Toda métrica adicional requer ficha com justificativa, direção, unidade, fórmula, denominador, agregação, ausências, arredondamento e limitações.

### H3.3. Incerteza e decisão

**Contraste.** Vincule ao ID de cada alegação a população, os casos, a unidade, os pares, os pesos efetivos e a medida usada no posto. Sejam `V₁` e `V₂` os valores originais de H3.2 ou do índice de H3.4. O contraste é `V₁ − V₂` quando maior é melhor e `V₂ − V₁` quando menor é melhor. O sinal positivo favorece a primeira configuração. Confira a identidade antes de arredondar.

Em médias pareadas de casos com pesos comuns, aplique às diferenças orientadas os mesmos pesos normalizados. Use `1/N` na acurácia padrão, `wᵢ / Σᵢ wᵢ` na ponderada e pesos iguais entre casos repetidos na consistência. Para custo ou tempo, some o consumo de todas as tentativas do caso, divida por `Rᵢ` e pondere as diferenças dessas médias por `Rᵢ/M` se os planos coincidirem. Com uma e três rodadas e vantagens por caso de +5 e −3 s, a vantagem operacional é `(5 − 9)/4 = −1 s`. A média de +1 s por caso requer outra ficha.

Se os pesos efetivos diferirem entre braços, inclusive por números distintos de rodadas, justifique previamente a comparação dos regimes e subtraia os agregados com seus próprios pesos. Não a apresente como efeito sob demanda comum. Para esse efeito, fixe previamente uma distribuição comum com suporte em ambos os braços e recalcule as duas medidas. Toda padronização ou ajuste que altere o alvo exige ID, fórmula, contraste e decisão próprios. Sem base comparável, não ordene.

**Incerteza.** Declare a fonte de incerteza que o intervalo cobre. Para uma lista fixa sem amostragem justificável, descreva a lista. Repetições aleatórias podem informar variação de execução condicionada àqueles casos. Não sustentam sozinhas inferência para novos casos.

- Para uma proporção com um indicador binário por unidade independente e mesma probabilidade de sucesso, pode-se inverter as caudas binomiais para obter um intervalo exato, inclusive com amostra pequena. A fórmula não se estende diretamente a médias fracionárias de repetições. Para diferenças pareadas, estime a incerteza do próprio contraste. Não a deduza da sobreposição de intervalos marginais.
- Em reamostragem, preserve pares, configurações e rodadas. Se cada grupo independente pertencer a um único estrato e o desenho permitir, sorteie grupos inteiros dentro dos estratos. Se um grupo atravessar estratos, não sorteie suas partes separadamente. Justifique como conservar a dependência, por exemplo sorteando o incidente com todas as variantes linguísticas na mesma multiplicidade e recompondo os pesos dos estratos em cada amostra. Recalcule a medida e o contraste pelo método registrado. Publique algoritmo, semente, índices conjuntos em ordem, forma de regenerá-los, número de amostras, quantis e interpolação. Com poucos grupos, eventos raros ou variância degenerada, justifique a cobertura. Sem método válido para o desenho, restrinja-se à descrição.
- Delimite antes da coleta a família de afirmações, inclusive pares do ranking, desfechos e subgrupos que orientam decisões. Para `m` contrastes e risco familiar `α`, uma opção conservadora é construir cada intervalo bilateral com confiança de pelo menos `1 − α/m` pelo ajuste de Bonferroni. Justifique alternativas e informe todos os contrastes planejados, sem reduzir `m` após ver os resultados.

Ver as fontes [NIST] em H9 para o intervalo binomial e Bonferroni. As regras de decisão a seguir são propostas do projeto.

Expresse diferenças de acurácia e consistência em pontos percentuais. Fixe a margem prática `δ > 0` na unidade do contraste e justifique-a com o impacto de uso. Para um intervalo ajustado `[L, U]`, aplique a regra antes de inspecionar posições.

| Condição | Conclusão permitida |
| --- | --- |
| `L > δ` ou `U < −δ` | Vantagem prática da primeira ou da segunda configuração, respectivamente |
| `L > −δ` e `U < δ` | Equivalência prática dentro da margem |
| Demais casos, inclusive contato com a fronteira | Evidência insuficiente para as decisões acima |

Valores pontuais exatamente iguais recebem empate descritivo. Falta de significância, arredondamento igual e evidência insuficiente não estabelecem equivalência. Publique a ordem descritiva separada das conclusões por par. Não infira uma hierarquia de mérito entre resultados inconclusivos nem propague equivalência por transitividade. Um valor de *p* isolado não autoriza uma posição superior.

### H3.4. Índices compostos

O autor explicita a decisão que exige combinar dimensões, quem definiu as preferências e que perdas podem ser compensadas. Antes da coleta, fixe referências de escala, direção, transformações, pesos, limites e restrições. Para soma ponderada, `I = Σⱼ wⱼ sⱼ`, com componentes normalizados `sⱼ` de 0 a 1 em direção favorável, pesos não negativos de soma 1 e índice adimensional exibido com duas casas conforme H3.2. Agregue por configuração e aplique a mesma escala a todas, sem redefinir seus extremos conforme os concorrentes. Com componente ausente, não redistribua seu peso e não publique o índice como oficial.

Identifique a população de uso e a participação efetiva de cada caso ou estrato em cada dimensão, separada do peso da dimensão no índice. Com dois casos de uma e três rodadas, o peso do segundo nas médias é 50% na acurácia padrão, 75% no tempo e no custo e 100% na consistência. Repetições destinadas a estimar variação não provam maior demanda. Se as bases diferirem, justifique a combinação e apresente a sensibilidade com base comum quando identificável. Se inviável, explicite o impedimento e limite a interpretação aos regimes sustentados.

Divulgue as medidas originais, a incerteza conjunta e os resultados sob faixas plausíveis de pesos, escalas e tratamento de perdas, incluindo inversões de ordem. Se a preferência mudar, restrinja a conclusão ao cenário que a sustenta. Sem justificativa ou análise de sensibilidade suficiente, o editor científico exclui o índice da classificação.

## H4. Reprodução e disponibilidade

### H4.1. O que foi verificado

Para cada conclusão, o autor identifica a operação realizada e quem a realizou (C02–C06). No **recálculo offline**, o leitor usa as observações congeladas para refazer a análise, sem conta, infraestrutura privada, API, inferência ou consumo de tokens. Uma **nova execução** produz outras observações. Uma **confirmação independente** exige que uma equipe sem impedimentos documente o que verificou e satisfaça H4.3. Conferir as contas só confirma a análise dos dados disponíveis.

Adotam-se os termos da ACM v1.1 [ACM] para a obtenção do resultado com a precisão declarada em múltiplas tentativas.

| Propriedade | Quem obtém o resultado | Como |
|---|---|---|
| Repetibilidade | Equipe original | Repete o procedimento no mesmo local, com o mesmo sistema e condições. |
| Reprodutibilidade | Outra equipe | Usa o mesmo procedimento, sistema e condições, com artefatos originais. O local pode mudar. |
| Replicabilidade | Outra equipe | Testa a mesma alegação em outro local, com sistema e artefatos desenvolvidos independentemente, sem usar os artefatos fornecidos pelos autores. |

O parecer discrimina o que foi reutilizado, reconstruído e alterado. Se a montagem for híbrida, o revisor independente limita a conclusão às etapas efetivamente verificadas. A leitura de um relatório, por si só, não demonstra nenhuma das três propriedades.

### H4.2. Duas informações obrigatórias

O curador registra, **separadamente para recálculo e nova execução**, data, versão, escopo, fonte, condições de acesso, itens faltantes e prova da última conferência (C06–C08).

- **Integral** se todos os insumos necessários à operação estão acessíveis ao público nas condições declaradas. No recálculo oficial, o acesso deve ser livre e gratuito.
- **Parcial** se apenas parte dos insumos está acessível, com indicação das etapas bloqueadas.
- **Histórica** se restam registros de uma configuração antes acessível cuja operação já não pode ser recuperada, como um serviço encerrado. Sem comprovação de acesso anterior ou atual, declarar disponibilidade desconhecida.

Em campo distinto, o revisor independente registra, por conclusão e operação, **não tentada**, **inconclusiva**, **concordante** ou **divergente**, com data, equipe, materiais, tentativas, estimativas, incerteza e parecer vinculados. Discrimine a compatibilidade das estimativas e o alcance da confirmação conforme H4.3. Um pacote integral pode nunca ter sido testado. Uma reprodução anterior documentada continua datada mesmo se o serviço desaparecer. O publicador atualiza separadamente a disponibilidade, o parecer e a situação dos selos (H7).

### H4.3. Critérios de concordância

No recálculo, conferir exatamente a revisão do protocolo, a integridade dos arquivos, os identificadores, inclusões e exclusões, denominadores, pesos, contagens e regras de cálculo. As coordenadas dos gráficos, os valores publicados na precisão declarada, empates e posições devem coincidir. Para cálculos por simulação, o autor fornece também as amostras ou índices de reamostragem, em ordem, e o método numérico. A tolerância experimental não corrige uma diferença aritmética.

Para nova execução, o autor fixa antes da coleta os elementos invariantes, as fontes de variação admitidas, a regra de decisão de cada desfecho e quais são indispensáveis a cada alegação (C04, C05). Em reprodução, conferem-se exatamente as versões e configurações designadas como invariantes, inclusive as provas de identidade de H4.4. Em replicação, demonstra-se que a montagem independente mede a mesma grandeza na população prevista. Uma diferença de objeto impede confirmar a alegação original, ainda que as médias coincidam.

**Mérito em cada estudo.** Registre separadamente em E as duas decisões sob H3.3, com a mesma orientação e margem prática `δ` quando aplicáveis. Em contrastes de mérito, inversão demonstrada exige vantagens práticas em sentidos opostos. Uma troca de sinal de estimativas próximas de zero não basta. Para outros desfechos, defina antecipadamente o que constituiria inversão ou justifique por que não se aplica.

**Concordância entre estudos.** Em resultado determinístico sob condições idênticas, exija a correspondência exata prevista. Para grandezas variáveis, justifique, em unidades naturais, a margem de concordância `Δ > 0` pela relevância e precisão da medição. Ela tem finalidade distinta de `δ`. Fixe nível de confiança, casos, repetições e controle de multiplicidade. Calcule para cada desfecho o intervalo ajustado `[a, b]` da diferença entre a nova estimativa e a original, incorporando a incerteza de ambas e a dependência entre elas. Registre se o intervalo cabe estritamente em `(−Δ, +Δ)` e aplique na ordem abaixo.

1. Se houver inversão demonstrada da conclusão ou se `a > Δ` ou `b < −Δ`, há divergência.
2. Se `a > −Δ` e `b < Δ`, há compatibilidade numérica. Registre concordância no alcance comum às duas conclusões. Se elas diferirem, a confirmação da conclusão original fica inconclusiva.
3. Nos demais casos, inclusive contato com uma fronteira sem inversão demonstrada, a concordância é inconclusiva.

Uma confirmação de vantagem ou equivalência exige concordância e a mesma decisão conclusiva nos dois estudos. Se ambos forem inconclusivos, só é possível confirmar compatibilidade numérica. Por exemplo, dois efeitos de +1 ponto percentual com intervalos de −2 a +4 e `δ = 2` deixam o mérito inconclusivo. Com `Δ = 5` e intervalo entre estudos de −4,3 a +4,3 pontos, há concordância numérica. Trocar o limite superior por +5 torna a concordância inconclusiva.

Mostre cada desfecho, inclusive os discordantes. Para uma alegação conjunta, a divergência em qualquer desfecho indispensável prevalece. Sem divergência, exija concordância em todos os indispensáveis no alcance alegado ou declare a confirmação inconclusiva. Aplique o mesmo limite à prova de reprodução em H7.

Sem critério prévio, limitar-se à comparação exploratória. O editor científico encaminha divergências a H8 e aplica C08 quando a classificação perder sustentação. Se o parecer original estiver em disputa, designa-se novo revisor independente, sem participação no estudo original nem na tentativa divergente.

### H4.4. Serviço remoto ou encerrado

Antes da coleta, fixe em A e B qual identidade é indispensável a cada alegação e como conferi-la (H2.3, H5.1). Por tentativa, registre provedor, região, janela UTC, cliente e versão, interface e versão, oferta e identificador solicitados, identificador efetivamente devolvido, revisão do serviço e identidade do modelo subjacente. Distinga o que foi solicitado, observado, atestado com prova ou mantido oculto, inclusive parâmetros efetivos, limites, política de repetição, cache, roteamento, incidentes e mudanças. Não complete campos desconhecidos com o nome solicitado. Nome comercial ou semente isolados não demonstram identidade de pesos, roteamento ou processamento.

| Alegação | Prova e decisão |
|---|---|
| Descrever a oferta observada | Com cliente, interface, acesso à oferta e janela comprovados, o editor pode autorizar a coleta para esse objeto mesmo com revisão interna oculta, se atendidos H1 e H5. Restrinja a descrição à oferta e ao período observados. |
| Comparar e ordenar | Exija também condições e estabilidade verificáveis no recorte proposto. Troca de serviço inseparável da ordem bloqueia a comparação. Mudança que afete a comparabilidade exige outra coorte. |
| Atribuir ao modelo | Exija identidade atestada do modelo e isolamento de H2.3. Sem eles, bloqueie essa atribuição. |
| Reproduzir ou fundamentar selo de reprodução | Exija prova dos invariantes do objeto original e de H4.3. Sem identidade suficiente para aquele objeto, retenha a confirmação e o selo. |

Se faltar prova essencial ao escopo registrado, interrompa a coleta afetada. Uma descrição mais estreita só pode prosseguir como prevista e validada para esse escopo. Aplique C11 se persistir conflito material.

Na descontinuação, o curador anexa o aviso ou registro datado de indisponibilidade e reavalia H4.2. O publicador identifica o resultado como histórico e o retira de comparações que exijam oferta atual. Mantém o recálculo dos dados arquivados se verificável. Um sucessor exige identificação e protocolo próprios. Respostas arquivadas permitem conferir a análise, sem demonstrar nova geração.

## H5. Ambiente e distribuição

### H5.1. Validação de ponta a ponta

Antes da coleta e após cada mudança relevante, o autor percorre a cadeia completa com casos de controle fora da amostra, incluindo um sucesso conhecido e uma interrupção prevista. Para cada componente e ligação, anexa ao inventário a versão observável e eventuais lacunas de H4.4, dependências efetivas, configuração sem segredos, entrada, saída esperada definida de antemão, saída observada, registro datado, critério de aceitação, responsável e impacto de falha (C04–C06).

| Etapa | Evidência mínima de validação |
|---|---|
| Preparação | Origem e resumo SHA-256 dos arquivos, esquema, partição, contagens e correspondência entre casos e gabarito. |
| Execução | Sistema, hardware, bibliotecas, aplicação, agente, ferramentas, instruções e modelo. Confirmar a entrada efetiva, a resposta ou o evento de falha e a identidade exigida em H4.4 para cada alegação. |
| Medição | Relógio e unidade, limites da medição, consumo, tarifa datada e intervenção humana. Comparar com os registros de controle. |
| Julgamento e publicação | Versões da rubrica, avaliador, transformação e agregação. Conferir a validação de H2.2, inclusive do juiz automatizado quando houver. Seguir cada identificador até a tabela, gráfico ou posição esperada, inclusive o destino da tentativa interrompida. |

Uma simulação de serviço valida apenas o trecho simulado. O autor assinala lacunas e interrompe a coleta afetada se faltar prova de uma etapa essencial. O editor científico documenta quais resultados anteriores dependem dela e exige nova validação antes da retomada. Desvios detectados depois da publicação seguem H8.

### H5.2. Rodadas com máquina virtual isolada

1. O curador identifica imagem, cadeia de discos, snapshot de referência, estado da memória, hipervisor, sistema convidado, kernel, CPU, memória, aceleradores, volumes, rede, relógio, localidade, serviços e política de cache. Define os campos invariantes e os que podem variar, com limites justificados.
2. Antes de **cada rodada**, inclusive repetição, e de cada reposição, o autor restaura o snapshot, registra evento, horário e identificadores, confere os resumos dos arquivos invariantes e compara o estado observado com o inventário. Verifica também a ausência de saídas e sessões da rodada anterior. Anexa a comparação ao registro individual antes de aceitar a rodada.
3. Registra à parte carga do hospedeiro, volumes externos, rede, limites do provedor e demais fatores fora do snapshot. Se houver diferença não prevista, bloqueia a rodada, preserva o registro e aplica a regra prévia de interrupção. A restauração por si só não comprova equivalência.

Em sistemas Debian, distinguir as seleções desejadas de `dpkg --get-selections` do estado efetivo, nome, arquitetura e versão de cada pacote consultados em `dpkg-query`. Inventariar separadamente binários locais, ambientes de linguagem, extensões, contêineres e pesos, com origem, versão e resumo quando acessível. Ver os manuais [Debian] em H9.

### H5.3. Condições de distribuição

O curador prepara imagens e conjuntos volumosos para o [portal](https://shvia.org). O GitHub guarda manifestos, referências, decisões e histórico. Em consonância com os princípios FAIR [FAIR], o manifesto pesquisável e legível por máquina relaciona identificador persistente, versão, autoria, procedência e transformações, protocolo, formato, esquema e vocabulário, tamanho em bytes, SHA-256, endereço de obtenção, licença por item, restrições, custódia e prazo de preservação.

Antes de liberar, o curador documenta direitos de redistribuição, minimização, risco de reidentificação e ausência de credenciais e dados privados, inclusive em camadas anteriores, memória, áreas temporárias, históricos e metadados. Na dúvida, bloqueia a distribuição. O publicador confere o arquivo baixado contra o manifesto, registra a data e disponibiliza instruções de leitura ou restauração. Alterações geram nova versão e novo resumo. Retiradas seguem C07 e C10, preservando apenas metadados seguros.

O plano de custódia sujeito a D3 identifica responsáveis, cópia autorizada separada da fonte primária, dependências preserváveis ou reconstruíveis com os direitos necessários, calendário de testes, transferência de custódia, fim da retenção, aviso e escalonamento. Sem plano viável e autorizado, bloqueie a distribuição e a classificação dependentes. Na transferência, registre itens, direitos, entrega, aceite e teste pelo sucessor.

Na cadência do plano, na sucessão e a cada alerta, o curador coordena um teste de restauração sem acesso à fonte primária nem ao serviço avaliado. O revisor independente, como terceiro alheio à equipe, obtém a edição pública da cópia autorizada, confere a integridade, recupera as dependências e refaz a conta de H6.2 em ambiente separado, sem rede após obter os materiais e sem ajuda da equipe original. Registre a edição, a data, o ambiente, as dependências, os valores de referência e obtidos e as lacunas. O curador comunica perdas ao editor e atualiza os registros de H4.2 e H6.4. O publicador dá aviso seguro. Retire material indevido também das cópias e impeça sua restauração. Acione custodiantes externos e registre os limites da retirada conforme H8.2.

Para material restrito, indicar motivo, acesso autorizado quando cabível e alternativa pública, como receita de reconstrução ou amostra sintética identificada. Explicar quais verificações ficam impossibilitadas. Um substituto didático não comprova números observados. Se faltar qualquer insumo necessário ao recálculo público real, o número perde elegibilidade oficial. O editor científico exclui ou suspende as posições dependentes, ou suspende a coorte se a extensão for incerta (C06–C08).

## H6. Publicação e classificação

### H6.1. Construir o pacote público

O curador prepara uma edição autocontida e identificada, com licença e instruções de leitura, que qualquer pessoa possa baixar e depois usar desconectada (C05–C08). Inclui arquivos de texto ou tabelas em formato aberto, codificação, separador, localidade dos números, dicionário de campos, unidades, códigos de ausência, chaves e relações. Documenta como conferir tamanho e integridade. Identifica a edição do protocolo, os termos de uso e o caminho público estável de cada volume. Se a análise exigir ferramenta, disponibiliza procedimento reproduzível em ferramenta livre, com versões, dependências, parâmetros e valores intermediários suficientes para conferência. Um painel interativo ou uma imagem isolada não basta.

Quando um caso puder ser identificado pelo texto, fornecer um identificador público sem vínculo reversível divulgado e somente as características necessárias à conta. O curador demonstra a correspondência entre os campos permitidos e os originais em conferência documentada. Se isso não permitir verificar uma alegação, sinalizar o limite na decisão.

O autor entrega três relações verificáveis, que podem ser tabelas ligadas por identificadores.

| Relação | Conteúdo obrigatório |
|---|---|
| Do plano à observação | Uma linha por ID do teto, com braço, caso, onda, gatilho e prova UTC, situação de reserva ou devida e todas as tentativas, inclusive a indicação explícita de nenhuma. Conservar valores primários suficientes, gabarito, julgamento, dados de consumo e tempo pertinentes, intervenções, inclusão por métrica e razão de cada exclusão |
| Da observação à medida | Uma linha por contribuição com chaves de origem, grupo × estrato, alvo, transformação, pares, peso efetivo em cada dimensão, numerador, denominador e versão da fórmula. Publicar tarifas, fatores de conversão, parâmetros e índices de reamostragem usados |
| Da medida à apresentação | Identificador de cada número no texto e célula, série ou ponto, contraste, intervalo e posição. Indicar conjunto de contribuições, operação e sentido, ordem de classificação, ID da edição, composição e tamanho da base de cada posto, vigência, escala e eixos, agregação em faixas, arredondamento, valor antes e depois da apresentação |

Para cada julgamento, publicar em forma segura o ID, regra e versões, vínculos e impedimentos, sequência de acessos, votos, fundamentos, alternativas defensáveis e sensibilidade, fechamento e revelação UTC. Para juiz automatizado, incluir identidade observável, controles de H2.2, validação independente e transformação executável offline dos registros congelados.

Uma decisão humana já consolidada pode entrar como observação se houver rubrica, votos e resolução auditáveis. Quando a avaliação depender de um serviço, conservar os julgamentos efetivos e a regra que os converte em números. Exigir uma nova consulta ao serviço para pontuar os registros torna o recálculo insuficiente. A verificação da correção do gabarito e do conteúdo original recebe parecer separado. Se a restrição esconder o que seria necessário para sustentar a alegação, limitá-la ou rejeitá-la mesmo quando a soma for possível.

### H6.2. Refazer e decidir

1. O revisor independente inicia com uma cópia da edição destinada ao público, conferida pelo manifesto. Registra origem, data, versões, integridade e o início da etapa desconectada. Não usa arquivos privados, sessões autenticadas, recursos pagos, APIs, inferência ou tokens de modelo.
2. Confere a unicidade das chaves e procura tentativas sem rodada, duplicações ao unir tabelas, IDs do teto omitidos, reservas indevidamente convertidas em perdas ou o inverso, rodadas ausentes, cobertura de todas as configurações e reconciliação das exclusões. Reconstrói os campos derivados a partir das observações. Não toma a coluna de pontuação final como prova do numerador. Percorre também o sentido inverso, da saída às tentativas e exclusões, conferindo o alvo e o total de pesos. Se faltar insumo essencial ou for preciso consultar o avaliador, bloquear a saída dependente.
3. Recalcula **todas** as medidas e incertezas, inclusive recortes, texto, tabelas e coordenadas dos gráficos. Confere versões, precisão, empates e classificações por H3 e H4.3. Registra para cada saída o esperado, o obtido, a diferença e o veredito, anexando a memória de cálculo. Amostragem de células só permite parecer parcial.
4. O autor responde a cada ressalva. O editor científico decide por identificador entre aprovar, restringir, rejeitar ou declarar inconclusiva a alegação. Uma divergência aritmética impede divulgar aquele número como oficial e bloqueia posições dependentes até correção e nova conferência. Se a versão já estiver pública, aplica-se H8.
5. O publicador confere que o download público sem autenticação contém exatamente os bytes revisados. Registra a conferência, data, URL, versão, resumo e acesso ao parecer. Se a distribuição falhar, publica o estado e a razão segura do bloqueio e retém os números afetados.

### H6.3. Ordenar sem extrapolar

O protocolo identifica a população, o período, o conjunto comum de casos, os orçamentos, a exposição, os recursos permitidos, a métrica primária, a direção e a regra de elegibilidade. O autor reconcilia em D cada configuração do recorte inicial de A com a lista da edição. Mostra fonte e data, convites, acesso, créditos, recusas, exceções e motivo de cada inclusão ou exclusão, inclusive antes da coleta. O revisor verifica se as mesmas condições levariam à mesma decisão com as marcas trocadas. O editor justifica a comparabilidade e limita a conclusão ao recorte documentado. Mudança relevante de finalidade, cobertura ou critério abre outra coorte.

Conferir por braço o teto e o plano devido conforme o gatilho comum registrado em H2. Uma reserva comprovadamente não ativada fica fora do denominador. Manter toda rodada devida e perdida no denominador de cobertura e aplicar H3. Para cada alegação, usar o mesmo alvo, suporte, pesos efetivos e denominadores da métrica no posto e no contraste. Sem comparabilidade ou cobertura exigida para a medida, não atribuir posto. Para acurácia, um único item devido sem gabarito defensável impede ponto oficial e posto em todos os braços na base comum, inclusive se todos falharem. Julgar a elegibilidade de cada outra métrica por sua própria cobertura e demais requisitos. Se alternativas plausíveis de julgamento ou de composição do índice inverterem a ordem, identificar cada cenário e condicionar a conclusão.

Para uma métrica orientada para que maior seja melhor, a **posição descritiva** de uma configuração é `1 + número de configurações elegíveis da mesma coorte com valor estritamente maior`. Para menor ser melhor, inverter a desigualdade. A base identifica os elegíveis da edição e seu total. A posição é um inteiro sem arredondamento. Usar valores exatos antes da apresentação, com postos 1, 1, 3 em caso de empate no topo. Exibir identificadores em ordem lexical dentro do empate apenas para leitura.

Publicar ao lado o quadro de pares de H3.3, distinguindo ordem observada, equivalência prática e evidência insuficiente. Em lista fixa sem base inferencial, indicar diferença descritiva e inferência inaplicável. O posto não mede distância nem prova superioridade. Para médias do mesmo alvo, conferir a diferença orientada dos valores exatos. Uma estimativa de outro alvo exige ficha e conclusão próprias.

Registrar separadamente o valor individual, o contraste, o ordinal, a composição e o tamanho da base, a edição, a data de referência e a vigência, com o estado de cada saída. Na suspensão, sinalizar o quadro anterior quando seguro. A retirada de qualquer elegível, mesmo o último, invalida a base corrente de todos os postos (C08). Só permanecem atuais os valores e contrastes com suporte independente demonstrado. Não renumerar automaticamente. Outra lista exige edição identificada com elegibilidade e contas novamente verificadas conforme H8.2.

### H6.4. Manter o registro

O publicador liga o registro inicial, revisões, pacote, parecer e decisão no [portal](https://shvia.org) na data de A. Inclui desfechos negativos, nulos e inconclusivos, interrupções e recusas com motivos. Identifica as alegações rejeitadas sem lhes dar caráter oficial. O GitHub conserva referências, decisões e manifestos seguros.

O editor compara todos os estudos iniciados com os relatórios e avisos em cada data devida. Registra a cobrança de cada pendência e suspende as posições vinculadas enquanto faltar divulgação exigida. Em caso de impedimento, o publicador mantém a data original para o aviso seguro, com motivo, extensão, responsável, lacunas e próxima data. A cada vencimento, o editor reavalia a justificativa e o publicador atualiza o aviso até resolver a pendência, sem apagar marcos anteriores.

Quem receber pressão material, mesmo informal, registra data, origem, interesse, pedido e ato afetado. O editor publica síntese segura, declaração aplicável, resposta motivada e efeito sobre o calendário. Crédito superveniente exige atualização e novo exame de impedimentos. O editor recusa adiamento comercial. Alegação técnica segue H8, sem embargo automático. Termo de veto impede o estudo oficial (C02).

O publicador mantém a prova de acesso de D2. Na frequência aprovada em D3, em cada transferência de custódia e diante de aviso de indisponibilidade, o curador testa a obtenção e a recuperação de cópia autorizada conforme H5.3. O revisor independente refaz as contas de H6.2 em ambiente separado, sem depender do serviço original ou da equipe. Registrar versões, integridade, resultados de referência, diferenças, situação por operação de H4.2 e aceite do sucessor quando couber. O curador comunica perdas ao editor e ao titular para aviso, escalonamento e providências de H8, inclusive ao fim da retenção. A retirada de C07 alcança também as cópias de recuperação. Impedir que uma restauração reintroduza material retirado.

## H7. Selos do projeto

Os seis selos a seguir seriam declarações próprias do SHVIA Benchmark sobre uma edição, um escopo e uma data (C02, C03, C06, C08–C10). Não representam certificação, parceria ou revisão da ACM, dos autores dos princípios FAIR ou de qualquer outra entidade. São independentes entre si.

| Selo proposto e alcance | Evidência para concessão | Exemplo de perda do requisito |
|---|---|---|
| Metodologia aberta · condição atual | Protocolo, emendas, regras de seleção, rubricas, fórmulas e decisões disponíveis publicamente, com versão e cronologia conferidas | Uma regra decisiva fica oculta ou a versão divulgada difere da aplicada |
| Dados abertos · condição atual | Dados do escopo declarado completos, em formato aberto, com dicionário, procedência, licença que permita acesso, reutilização e redistribuição, sem autorização individual | Campo essencial removido, licença incompatível ou acesso condicionado |
| Artefatos disponíveis · condição atual | Inventário e arquivos necessários ao objetivo indicado, recuperáveis em local persistente, com integridade e instruções conferidas. Distinguir explicitamente recálculo de execução | Perda do arquivo, divergência de resumo ou dependência indispensável indisponível para o objetivo |
| Verificação interna · realização datada | Outra pessoa da equipe, identificada e distinta do autor da análise, refez os controles declarados e registrou resultados concordantes e limitações | Falta de registro, mera autodeclaração do autor ou discrepância material não resolvida |
| Reprodução independente · realização datada | Equipe externa desimpedida obteve os resultados principais em nova execução com os artefatos originais. Exigir parecer e evidências públicos de identidade dos invariantes e concordância de H4.3 no escopo declarado. A confirmação de mérito exige a mesma decisão demonstrada nos dois estudos | Só houve recálculo, conflito de interesse, versão incorreta ou conclusão posteriormente invalidada |
| Revisão por pares · realização datada | Especialista independente da autoria, com competência documentada, examinou desenho, análise e limites em parecer de mérito publicado com resposta e decisão editorial | Leitura apenas formal, conflito, parecer retirado ou alteração substantiva sem nova revisão |

**Ficha por pedido.** Vincular mandatos e interesses de H1.1. Ninguém verifica ou decide o próprio pedido. Substituir quem tiver de avaliar o próprio trabalho, inclusive o verificador interno ou integrante da equipe de reprodução.

| Responsável | Registro específico |
|---|---|
| Proponente | ID e tipo do selo … · edição … · objetivo e alegações … · operação … · equipe … · data … · provas … |
| Revisor independente da ficha | ID … · requisitos e prova por item … · verificações e lacunas … · parecer e data … |
| Editor científico | ID … · conferência adicional quando aplicável … · decisão e fundamento … · validade … · próxima conferência … · gatilhos de revisão … |
| Publicador | ID … · estado e data … · aviso e destinatários … · contestação … · decisão anterior … · histórico e prova de execução … |

Para **revisão por pares**, o editor confere também a competência do especialista e o parecer de mérito. Essa conferência complementa a do revisor da ficha. Com apenas autor, parecerista e editor, o pedido aguarda um quarto participante independente para verificar a ficha. Para **reprodução independente**, limitar o reconhecimento ao resultado comprovado. A concordância numérica de dois estudos inconclusivos não confirma vantagem ou equivalência. Replicação com artefatos independentes recebe registro próprio de H4.

**Validade proposta em D4.** Por tipo, o ato de adoção fixa critério de duração, periodicidade e gatilhos conforme a estabilidade do acesso, dos direitos e da evidência. Sem esse regime, não há concessão. O editor fundamenta na ficha as datas UTC de fim de validade e de próxima conferência, esta até o vencimento. Para condição atual, reexaminar acesso e requisitos em vigor. Para realização datada, reexaminar a prova do fato no período declarado. O fim posterior de um serviço, por si só, não invalida esse fato.

O publicador exibe ID, edição, escopo, responsável, prova, datas, decisão, estado e via de contestação de H8. Registra e comunica cada mudança aos afetados. As transições abaixo valem para os seis selos.

| Evento | Estado e providência |
|---|---|
| Dúvida material, conferência ou validade vencida sem renovação | Marcar imediatamente **em análise**, com razão e data, e suspender exibição como válido. O editor exige reavaliação. |
| Prova ausente ou requisito comprovadamente perdido | O editor determina **retirada** fundamentada. Preservar no histórico apenas a realização que tenha sido válida, com limites, e o registro da decisão. |
| Errata | Pôr em análise cada selo alcançado e registrar o exame por requisito. Retirar se invalidado. Preservar no histórico o que continuar demonstrado na edição anterior. Toda nova edição começa sem selos. |
| Renovação ou restabelecimento na mesma edição | Exigir nova prova, parecer independente e decisão motivada do editor, com novas datas e publicação do estado **válido**. |

Nenhum selo dispensa a verificação de H6.

## H8. Contestação e correção

### H8.1. Processo e prazos propostos

Estas regras dependem de D2. Contar dias corridos em UTC, com dia 1 no dia seguinte ao marco. Os prazos não impedem informar erro ou risco posteriormente. O registro do estudo indica o canal de mérito. Para exposição de informação sensível, usar o [canal privado](../../SECURITY.md).

**Falha de acesso.** Uma entrega frustrada isolada aciona a contingência e mantém aberto o prazo prejudicado. Só caracteriza indisponibilidade do canal se o teste revelar falha da via para o escopo afetado ou se não houver prova válida de funcionamento. Diante desse risco, o publicador avisa imediatamente, aciona a contingência de D2, registra início, extensão e próxima verificação e repete os testes de H1.1. Sem via comprovada, o editor bloqueia admissões, inícios e divulgação oficial de resultados e suspende as classificações afetadas. Manter os avisos de C06 e a proteção de C07. A retomada exige prova renovada e, para postos, H8.2. Reabrir integralmente os prazos prejudicados com nova comunicação.

**Notificação comum.** Em cada fase, o responsável envia de imediato o fundamento e a evidência utilizável a todos os afetados. Até cinco dias do marco, comprova entrega por destinatário com recibo datado que identifique conteúdo e versão. Registrar tentativas e falhas, acionar a via alternativa assim que falhar e manter o limite original. Sem comprovação integral, não encerrar o contraditório nem o prazo de recurso. O prazo comum de quinze dias para cada manifestação começa no dia seguinte à última ciência comprovada. Novo material relevante exige nova notificação a partir do recebimento desse material e reabre o prazo integral para todos na fase atingida.

1. **Proteger e receber.** Ao tomar ciência, curador e publicador contêm imediatamente possível exposição. O publicador preserva contatos e anexos sensíveis em canal reservado. Aceita indicação verificável sem identidade pública. Em até cinco dias do recebimento, acusa recebimento e publica extrato seguro com ID, revisão, argumento, evidência, providência solicitada e andamento.
2. **Definir a instância e ouvir.** Aplicar H1.1 de imediato. Para questão só de mérito, atua o editor original desimpedido. Se envolver sua conduta, habilitação ou interesse, inclusive em questão mista, atua desde a triagem seu substituto. Se envolver o titular como parte ou atingir sua atuação, o substituto institucional assume as designações. Ao tomar ciência, o editor habilitado verifica riscos, ordena as suspensões de C08 e notifica os substitutos e as partes, estas para resposta. O marco é o recebimento da contestação. Registrar alcance, razão e próxima verificação mesmo se não suspender. A cautelar pode anteceder o contraditório.
3. **Decidir.** Publicar respostas ou sínteses fiéis e registrar ausências, sem inferir concordância. Com parecer independente E, o editor decide em até quinze dias do encerramento do contraditório. Registra fatos, dissensos, incertezas, fundamentos, efeitos e providências. O editor comunica a decisão a partir da data do ato e o publicador a liga às saídas afetadas.
4. **Recorrer.** Qualquer interessado pode recorrer no prazo comum contado da comunicação da decisão. O titular habilitado convoca pela ordem prévia um julgador sem participação em qualquer fase anterior do caso. O julgador notifica para contrarrazões a partir da interposição e decide em até quinze dias do fim do prazo comum de contrarrazões. Confirma, anula ou devolve com razões e comunica a decisão desde o ato. Sem recurso, registrar o término do prazo. Fato novo relevante admite reabertura vinculada ao processo anterior.
5. **Cumprir.** Em até cinco dias de cada decisão, o publicador registra a execução ou pendência, com responsável, prazo e próxima conferência. Publica prova segura em até cinco dias do cumprimento. Preservar a urgência de C07–C08. Contestação ou recurso por si só não suspende atos.

**Atraso ou impedimento.** O silêncio de quem podia responder ou recorrer não constitui atraso. No primeiro dia após o vencimento de prazo para ato obrigatório não praticado, inclusive notificação ou registro de cumprimento, o publicador registra atraso, causa e nova data. Nesse mesmo dia, o titular habilitado encaminha ao substituto. Impedimento exige substituição imediata. Sem instância válida, registrar tentativas, manter o processo aberto e as cautelares necessárias, sem aprovação por silêncio. O autor do ato nunca julga o recurso. Decisão sem contraditório ou por impedido volta a exame.

### H8.2. Diagnosticar e propagar

O curador preserva evidências permitidas da edição contestada. O revisor verifica se o problema é de identidade dos materiais, aritmética, desenho, variação experimental ou interpretação. O autor percorre as dependências de H6.1 até todas as alegações, postos e selos. Aplicar de imediato as cautelares de C08 aos postos dependentes, inclusive de terceiros, ou à coorte se o alcance for incerto. Rever cada selo por H7. Após parecer independente, o editor decide por saída, separando valor, contraste, ordinal, base e vigência de H6.3. Evitar compensar um erro alterando a regra de análise.

| Situação | Providência e prova de encerramento |
|---|---|
| Erro localizado, inclusive após a publicação | Emitir F com causa e diferença antes/depois. Refazer todas as contas dependentes e a ordem da base elegível pela regra original antes de publicar a edição corrigida. Mesmo errata sem efeito numérico explicita como a ausência de efeito foi verificada |
| Falha que inviabiliza a conclusão | Retratar os itens identificados, sinalizar o original seguro, retirar postos sem suporte e selos que perderam o requisito e explicar por que uma errata seria insuficiente |
| Dado sensível ou direito de distribuição inválido | Remover o acesso controlável de imediato, acionar responsáveis pelas cópias e seguir o processo privado. Preservar recibo sanitizado e metadados seguros. Evitar links, trechos e resumos digitais que reidentifiquem o dado. Se inviabilizar recálculo, retirar números e postos dependentes. Só reexaminar com pacote seguro suficiente |
| Modelo retirado de serviço | Anexar a evidência de H4.4, atualizar disponibilidade e separar a série histórica da lista corrente. Reexaminar os selos por escopo. Não imputar ao sucessor os números antigos |
| Reprodução independente divergente | Anexar ambos os relatórios e os registros de H4.3. Distinguir datas de coleta e de recebimento. Se o parecer original estiver em disputa, exigir novo revisor alheio aos dois trabalhos. Conferir invariantes, população, perdas, margens e intervenções. Distinguir mudança de objeto, inconclusão e divergência válida. Suspender alegações comprometidas, inclusive postos e selos dependentes, até reavaliação independente |

Se o recálculo coincidir e a nova execução divergir, conservar os dois fatos. O editor pode restringir a conclusão à janela observada, declarar a incerteza ou retratar uma alegação que tenha perdido sustentação. Não escolher a execução mais favorável, fundir estudos sem plano nem alargar tolerâncias após observar a diferença. Uma nova investigação exige outro protocolo.

O publicador mantém avisos em ambas as versões quando seguras, data e responsável pela propagação no portal, nos manifestos, nas tabelas, nos gráficos, nos selos e no histórico. Notifica os afetados e vincula as versões seguras nos dois sentidos. Não reescreve tags publicadas. Quando a exposição atingir o histórico, interrompe a distribuição ao alcance do projeto e solicita tratamento privado ao hospedeiro. Registra o alcance real da contenção, inclusive cópias que não controla. Reativação exige pacote elegível, recálculo de H6.2, novo parecer independente, decisão de C08 e conferência pública. Persistindo a dúvida, manter a suspensão e informar quando será reexaminada.

## H9. Fontes e alcance

Consulta em 27/12/2026. As fontes externas orientam conceitos e métodos. Os deveres, a estrutura decisória, o acesso offline obrigatório, os prazos, os critérios de classificação e os seis selos propostos são escolhas do SHVIA Benchmark. Não se reivindica adoção ou endosso externo.

- **[ACM]** Association for Computing Machinery. [*Artifact Review and Badging*](https://www.acm.org/publications/policies/artifact-review-and-badging-current), versão 1.1, 24/08/2020. H4 segue a terminologia dessa edição. H7 aproveita a distinção entre avaliar artefatos, disponibilizá-los e validar resultados. O texto da política foi consultado em [cópia indexada da publicação](https://prod-www.acm.bloomreach.cloud/publications/policies/artifact-review-and-badging-current). O acesso HTTP direto à política retornou 403 neste ambiente. A página [*Reproducibility and Artifact Evaluation*](https://sigsim.acm.org/conf/pads/2023/blog/artifact-evaluation/) da ACM SIGSIM PADS 2023 confirma a remissão à versão 1.1 e descreve os critérios aplicados pelo evento. Não se presume que o endereço dinâmico continue a servir essa edição.
- **[FAIR]** Mark D. Wilkinson e colaboradores. [*The FAIR Guiding Principles for scientific data management and stewardship*](https://pmc.ncbi.nlm.nih.gov/articles/PMC4792175/), *Scientific Data* 3, 160018, 15/03/2016, DOI `10.1038/sdata.2016.18`. H5 e H6 aplicam localização, acesso, interoperabilidade e reutilização a identificadores, metadados, formatos, licenças e procedência. Os princípios A1.2 e A2 admitem controle de acesso quando necessário e recomendam preservar metadados quando o objeto já não está disponível. Por isso, atender a esses princípios não basta para habilitar um número no ranking.
- **[NIST]** NIST e SEMATECH. *NIST/SEMATECH e-Handbook of Statistical Methods*, edição eletrônica consultada na data acima, [7.2.4.1, *Confidence intervals*](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm) e [7.4.7.3, *Bonferroni's method*](https://www.itl.nist.gov/div898/handbook/prc/section4/prc473.htm). Fundamento para os intervalos binomiais e o controle simultâneo exemplificados em H3.3.
- **[Debian]** Projeto Debian, manuais [*dpkg(1)*](https://manpages.debian.org/bookworm/dpkg/dpkg.1.en.html) e [*dpkg-query(1)*](https://manpages.debian.org/bookworm/dpkg/dpkg-query.1.en.html), pacote dpkg 1.21.22, 11/05/2023. Fundamentam a distinção em H5.2 entre seleção de pacotes e consulta à base de instalação.

Na revisão H2 foi possível reconsultar NIST, Debian e a página do PADS. Houve limitação de acesso direto à política da ACM e ao artigo FAIR. Conservam-se as referências de H1, sem afirmar nova verificação integral desses dois originais. Para fontes futuras, o autor assinala explicitamente “não verificada”, o motivo e a alegação dependente até obter o original ou retirar a dependência.

## A. Protocolo

Os apêndices A a F são modelos preenchíveis. Substitua cada `…`, repita as linhas necessárias e escreva “não aplicável” com motivo quando couber. Registre identificador, revisão, data UTC, nome ou identificador público do responsável e vínculo ao registro anterior em cada documento. Uma referência deve localizar a evidência sem revelar material protegido. Repita o registro abaixo em A, D e E para cada pessoa e ato, inclusive triagem, arbitragem, suplência e recurso. Vincule B, C e F quando couber.

| Ato, pessoa, função e mandato | Ordem, critérios, recusas e designação | Declaração inicial, versão e UTC | Confirmação prévia ao ato ou alteração, versão e UTC | Crédito, pressão e resposta | Impedimento, substituto, prova e atos a rever |
|---|---|---|---|---|---|
| … | … | … | … | … | … |

Registrar também declaração negativa e confirmação sem mudança. Identificar a fonte, valor ou faixa e condições do crédito, momento da oferta, influência possível e resposta pública segura a cada pressão, inclusive informal. A declaração de quem atua não decide o próprio impedimento.

Em A, congele antes da coleta as regras, os campos e as provas já disponíveis. Registre os fatos futuros, como votos, ativação e estimativas, em B–E vinculados à versão de A, sem sobrescrever o protocolo. Ao autorizar o início, o editor registra o ato separadamente pela chave e versão do protocolo depositado. O autor transcreve em D o ID e a hora UTC desse ato.

| Campo | Preenchimento |
|---|---|
| Mandato e objeto | Estudo … · origem … · modalidade … · finalidade … · questão … · população, local e período … |
| Autoridade | Constituição e Handbook aplicáveis … · vigência e atos … · protocolo e versão … · registro público, data, resumo e prova de anterioridade … · chave do estudo para vincular o futuro ato de início … |
| Pessoas e interesses | Funções e substitutos … · vínculos, conflitos, créditos e financiamento … · independência e impedimentos … · produto próprio e designações externas … |
| Condições de abertura | D1 e D2 … · titulares e suplentes habilitados … · canais comum e reservado … · teste datado de recebimento, encaminhamento, recurso e substituição … · contingência, falha e reteste … · plano D3 em B … |
| Alegação primária | ID … · hipótese nula e alternativa ou finalidade descritiva … · parâmetro … · desfecho … · direção … · comparador … · margem prática e justificativa … |
| Casos | Unidade e grupos … · quadro amostral … · seleção, estratos e pesos … · inclusão e exclusão … · piloto e exposição … · gabarito, rubrica, discordância e arbitragem … |
| Referência | Versões … · votos independentes … · ordem, cegamento, limites e controles alternativos … · terceiro voto e arbitragem … · fechamento e revelação … · alternativas conjuntas e regra se mudar a decisão … |
| Juiz automatizado | Tarefa … · controles externos à amostra … · identidade, estilo e ordem … · limiar, teste, responsável independente e bloqueio … · insumos para recálculo … |
| Configurações | Aplicação … · agente … · modelo/serviço … · demais componentes … · fator isolado … · orçamento por braço … · pareamento, ordem e alocação … |
| Seleção | Universo de candidatas, fonte, corte e lacunas … · critérios objetivos … · convites, equivalência de acesso, créditos, recusas, exceções e justificativas por ID … |
| Dimensionamento | Casos independentes … · premissas e fontes … · cálculo de poder ou precisão … · repetições por caso e justificativa … · perdas previstas … |
| Ondas | Teto e lista de IDs por braço … · obrigatórias e reservas … · gatilho comum, data e prova … · alvo efetivo … · regra de parada, estimador, intervalo e controle do erro sequencial … |
| Coleta | Inventário B … · controles … · recursos … · invariantes e tolerâncias justificadas … · relógios … · ajuda permitida … · falhas, ausências, reposições e exclusões … |
| Análise | Fichas de métricas e fórmulas … · denominadores … · pesos e sensibilidade … · contrastes e famílias … · incerteza e multiplicidade … · critérios de concordância, empate e posição … |
| Ficha por medida e contraste | ID, população, unidade e sentido … · N, Rᵢ, M, pares, amostras desiguais e pesos efetivos … · prioridade da ausência de gabarito na acurácia em todos os braços (H2.4) … · destino de cada evento por métrica … · grupo × estrato, índices e dependências … · estimativa exata e exibição … |
| Índice e concordância | Bases, funções, pesos por dimensão e caso … · justificativa, medidas originais e cenário comum separado … · δ, Δ, incerteza conjunta, inversão e fronteiras por alegação … |
| Fronteiras | Confirmatórias … · exploratórias … · dados já conhecidos … · análises intermediárias … · pausas e retomada … · encerramento e prioridade dos critérios … |
| Custódia e calendário | Autorização … · proteção … · distribuição e preservação … · data de divulgação mesmo se inconclusivo … · canal de contestação … |
| Controle de mudanças | Emenda, motivo, versão anterior, conhecimento dos dados e vigência … · parecer prévio … · decisão de início, responsável e data … |

## B. Inventário

| ID do item e função | Versão, origem e autor | Dependências e configuração | Formato, bytes e SHA-256 | Licença, acesso e endereço | Custódia e retenção |
|---|---|---|---|---|---|
| … | … | … | … | … | … |

| Etapa ou ligação | Entrada de controle | Esperado e critério | Observado e evidência | Impacto e providência | Validador e data UTC |
|---|---|---|---|---|---|
| … | … | … | … | … | … |

- **Dados** — caso … · grupo … · partição … · classe … · origem e transformações … · exposição por configuração … · gabarito e votos … · autorização e revisão de privacidade …
- **Ambiente** — hardware … · sistema e kernel … · bibliotecas … · seleções … · pacotes instalados com arquitetura e versões … · software externo … · snapshot, volumes e estado de memória … · equivalência … · fatores externos …
- **Serviço** — provedor, região e período … · cliente e interface … · ID solicitado e devolvido … · revisões de serviço e modelo atestadas ou opacas … · invariantes e provas por alegação … · interrupção e mudança de coorte … · parâmetros … · controle de mudanças … · aspectos desconhecidos … · alternativa e limites …
- **Julgamento** — rubrica, conjunto de controle, versões, votos e avaliação independente … · protocolo de acesso … · registro individual C … · transformação offline …
- **Preservação D3** — objeto, responsável, autoridade, duração e calendário … · cópia autorizada em domínio de falha distinto … · dependências e licença … · restauração testada … · recálculo offline por terceiro, resultado e data … · sucessão e transferência testada … · retirada inclusive das cópias … · falha, escalonamento e nova verificação …
- **Distribuição** — verificação de credenciais e metadados … · URL e data da conferência … · disponibilidade para recálculo … · disponibilidade para execução … · restrições e alternativas … · reavaliação prevista …

## C. Registro individual

Manter uma linha por ID do teto em cada braço, inclusive reservas inativas. Ligar de zero a várias fichas de tentativa a essa linha. Um vínculo de reposição aponta para a tentativa anterior, sem sobrescrevê-la.

| Campo | Preenchimento |
|---|---|
| Identidade | Estudo … · protocolo … · configuração … · grupo … · caso … · rodada … · tentativa … · anterior … |
| Ativação | Onda … · condição e comprovante UTC … · reserva inativa ou devida … · pontuada, ausente sem tentativa ou ausente após tentativa … · estrato e par … |
| Condições iniciais | Inventário … · restauração e hora … · comparação de invariantes … · variações externas … · parâmetros e semente quando aplicável … |
| Observação | Entrada ou referência segura … · início e fim UTC … · relógio e duração … · saída original autorizada ou motivo de ausência … · evento terminal e evidência … |
| Intervenção | Quem … · quando … · conteúdo e justificativa … · autorização … · efeito sobre o resultado … |
| Julgamento | Gabarito comum e versão ou motivo de indefensabilidade … · regra … · votos originais … · divergência e resolução … · classe final … |
| Trilha da decisão | Pessoas e registros de interesse … · informação visível e horário UTC de cada acesso e voto … · terceiro voto antes do acesso aos demais … · razão por alternativa mantida ou excluída … · decisão, fechamento e revelação UTC … · sensibilidade conjunta … |
| Serviço avaliador | ID de B … · ordem e variante … · julgamento congelado … · conversão … · prova e limites da validação … |
| Tratamento | Causa … · comprovante … · decisão e instante … · reposição … · desvio … · inclusão por métrica, valor, peso e justificativa de exclusão … |
| Contribuição | ID e versão da ficha … · unidade … · denominador devido … · par ou ausência … · peso efetivo … · se faltar gabarito, ausência de acurácia mesmo em falha … · cobertura por medida, pares e consumo preservados quando observados … · efeito sobre estimativa, limites e posto … |
| Recursos | Quantidades por item … · tarifas e moeda … · parcelas fixas … · descontos e créditos … · custo … · tempo … |
| Rastreabilidade | Registro de origem … · transformação pública … · restrições … · conferência do curador … · saídas dependentes … |

## D. Relatório

| Campo | Preenchimento |
|---|---|
| Identificação pública | Estudo e revisão … · modalidade e origem … · mandato … · registros de protocolo e inventário … · cronologia e encerramento … |
| Responsabilidade | Autoria e contribuições … · interesses, financiamento e créditos … · pareceres, respostas e decisões … |
| Admissão e divulgação | Prova vigente de canais e contingência … · rol inicial, convites, condições, recusas, desvios e seleção final … · chave do estudo e versão imutável de A … · ID e hora da autorização após registro e parecer prévio, antes da primeira tentativa e de qualquer observação oficial … · data prevista e realizada ou aviso, pressão, decisão, cobrança, histórico e próxima atualização … |
| Cobertura | População e janela … · elegíveis e excluídos por motivo … · grupos independentes … · rodadas planejadas, pontuadas e ausentes … · tentativas interrompidas e repostas … |
| Reconciliação por braço | Teto … = inativas … + devidas … · devidas … = pontuadas … + ausentes sem … e com tentativa … · dessas ausentes, quantas por falta de gabarito em cada categoria, inclusive falhas sem zero … · rodadas tentadas, cobertura da acurácia, pares avaliáveis e cobertura por recurso … · prova do gatilho … · alvo atingido … · recursos observados, lacunas e subtotais … |
| Qualidade da evidência | Gabarito e discordâncias … · exposição … · validação … · desvios … · intervenção humana … · limitações de atribuição e de generalização … |
| Resultados | Desfecho principal … · demais desfechos, inclusive desfavoráveis e inconclusivos … · análises exploratórias … · perdas e sensibilidade … · tabela de contrastes e interpretação … |
| Robustez | Desacordos, cenários conjuntos e efeito após arbitragem … · juiz e validação … · ID, unidade e pesos efetivos por dimensão … · contraste exato … · cenários alternativos e conclusão condicionada … |
| Classificação | Coorte e vigência … · candidatas e elegibilidade … · ordem descritiva … · pares inconclusivos … · exclusões e suspensões … |
| Estado por saída | ID e edição … · valor … · contraste … · ordinal … · integrantes e tamanho da base … · validade de cada um e motivo … · ficha própria H7 por selo … · responsáveis e próxima conferência … |
| Acesso | Pacote, esquema e instruções offline … · disponibilidade por operação … · demonstrações efetivas … · selos e escopo … · atualização e contestação … |

| Alegação e saída | Observações, exclusões e pesos | Fórmula e versão | Conta antes e após arredondamento | Incerteza e contraste | Decisão e limites |
|---|---|---|---|---|---|
| … | … | … | … | … | … |

## E. Parecer independente

| Campo | Preenchimento |
|---|---|
| Mandato | Parecer prévio, de mérito, de reprodução ou sobre emenda … · objeto, versão e SHA … · competência … · vínculos, financiamento e prova de independência … |
| Material | Arquivos e resumos … · acesso e data … · lacunas … · ambiente … · o que foi reutilizado ou reconstruído … |
| Método | Pergunta e anterioridade … · desenho e mensuração … · amostra, exposição, gabarito, inferência e desvios … · controles … · protocolo de comparação usado … |
| Operação efetiva | Leitura, recálculo, nova execução ou replicação … · cobertura … · memória de cálculo offline … · incidentes … · evidência de concordância ou divergência … |
| Comparação por alegação | Cada estimativa e intervalo … · δ e mérito em cada estudo … · mudança de objeto ou inversão demonstrada … · diferença entre estudos, intervalo conjunto e Δ … · compatibilidade … · alcance da confirmação … |
| Controles | Composição e acesso … · validação do juiz … · sensibilidade … · identidade de serviço e limites … · tetos, pares, reservas, pesos e fronteiras … · verificação do conteúdo e da aritmética em separado … |
| Encaminhamento | Objeções, gravidade e correções exigidas … · recomendação fundamentada por alegação … · limitações … · data e assinatura … · resposta do autor e decisão editorial vinculadas … |

| Artigo ou alegação | Operação e insumos | Esperado | Obtido e diferença | Critério prévio | Veredito e providência |
|---|---|---|---|---|---|
| … | … | … | … | … | … |

## F. Errata

Usar também para retratação, retirada e restabelecimento, identificando a modalidade. Registrar apenas referências seguras.

| Campo | Preenchimento |
|---|---|
| Processo | ID … · tipo … · data e origem do alerta … · edição e saídas afetadas … · canal e marco dos prazos … |
| Apuração | Fato … · evidência segura … · causa … · responsáveis e impedimentos … · medida cautelar, alcance e data … |
| Contraditório | Notificações … · respostas e divergências … · parecer … · decisão motivada … · recurso, julgador e desfecho … |
| Relógio por ato e parte | Responsável … · fato gerador UTC … · envio, prova de ciência ou falha … · contingência … · última ciência e prazo comum … · nova prova e reabertura … · atraso, escalonamento, nova previsão e prova da execução … |
| Mudança | Antes … · depois … · justificativa … · alternativas rejeitadas … · edição sucessora ou razão para não substituir … |
| Propagação | Tabelas, gráficos, postos e selos … · novo recálculo … · avisos e destinos atualizados … · recibos e cópias fora de controle … |
| Mapa por ID | Dependências alteradas e preservadas … · motivo … · valor, contraste, ordinal, base e edição … · parecer E … · ficha H7, suspensão ou retirada … · edições em ambos os sentidos … · prova de distribuição e nova conferência … |
| Proteção e encerramento | Remoção e metadados seguros … · restrição remanescente … · ato de restabelecimento ou manutenção da suspensão … · próxima revisão … · publicador e data … |

## G. Exemplo de recálculo

### G.1. Plano fictício SUP-1

Este exercício usa somente dados inventados. Nenhum serviço foi consultado. A pergunta é quantos dos seis chamados fixos cada configuração fictícia encaminharia à categoria definida pelo gabarito. As categorias são acesso à conta (A), cobrança (C) e conexão de rede (R). Atribuir a categoria correspondente ao pedido explícito. Não há chamados com dois pedidos. A lista contém dois exemplos de cada categoria para tornar os erros visíveis. Não representa a frequência real das demandas.

| Caso | Texto sintético | Gabarito |
|---|---|---|
| 01 | Preciso recuperar o acesso à minha conta. | A |
| 02 | Quero desbloquear meu usuário. | A |
| 03 | Preciso da segunda via da fatura. | C |
| 04 | Quero corrigir uma cobrança duplicada. | C |
| 05 | Minha conexão de rede cai toda hora. | R |
| 06 | O sinal da rede não chega à sala. | R |

**Regra definida para o exercício antes da tabela de respostas.** Usar os mesmos seis casos para X e Y, uma rodada por caso, sem ajuda, sem pesos adicionais. Encerrar após as doze rodadas previstas e eventuais reposições permitidas. O desfecho primário é a acurácia de H3.2. Erro de classificação vale zero. Uma interrupção externa registrada antes de haver resposta permite uma única reposição em estado equivalente. Conservar a tentativa interrompida, excluí-la da acurácia e somar seus recursos. Sem reposição válida, aplicar H3.1. Para comparar somente esta lista, ordenar por acurácia exata segundo H6.3. Não há teste de hipótese nem desempate por custo.

Para ilustrar as medidas secundárias, usar um relógio fictício em segundos inteiros e tarifa fictícia de R$ 0,02 por segundo de tentativa na data do exemplo, 27/12/2026. Sem parcelas fixas, créditos ou descontos. Cada tentativa custa `0,02 × segundos`. Nenhum valor foi pago.

### G.2. Tentativas individuais

O identificador da rodada combina configuração e caso. As letras finais em X03a e X03b distinguem as duas tentativas da mesma rodada. O traço representa ausência de resposta e de pontuação na tentativa substituída.

| Tentativa | Caso | Configuração | Gabarito | Saída | Evento | Segundos | Acerto |
|---|---|---|---|---|---|---:|---:|
| X01 | 01 | X | A | A | concluída | 2 | 1 |
| X02 | 02 | X | A | A | concluída | 3 | 1 |
| X03a | 03 | X | C | — | interrupção I1 | 1 | — |
| X03b | 03 | X | C | C | repõe X03a | 2 | 1 |
| X04 | 04 | X | C | A | concluída | 3 | 0 |
| X05 | 05 | X | R | R | concluída | 4 | 1 |
| X06 | 06 | X | R | R | concluída | 3 | 1 |
| Y01 | 01 | Y | A | A | concluída | 2 | 1 |
| Y02 | 02 | Y | A | C | concluída | 2 | 0 |
| Y03 | 03 | Y | C | C | concluída | 3 | 1 |
| Y04 | 04 | Y | C | C | concluída | 2 | 1 |
| Y05 | 05 | Y | R | R | concluída | 3 | 1 |
| Y06 | 06 | Y | R | C | concluída | 3 | 0 |

**Registro fictício I1.** No segundo 1 de X03a, o registro do hospedeiro indica parada externa do ambiente antes de qualquer saída. O registro de coleta indica zero respostas. A decisão de repor precede a leitura de X03b. A conferência de restauração registra a mesma imagem inicial, mesma configuração, nenhuma saída residual e o mesmo texto 03. A única exclusão da acurácia é X03a. O erro X04 continua na conta.

### G.3. Conta e limite da conclusão

Há treze tentativas para doze rodadas pontuadas, sem lacunas. Para cada configuração, `N = M = 6` e todo `Rᵢ = 1`. A tabela de contagens cruza gabarito e saídas pontuadas. As três posições de cada vetor correspondem, nessa ordem, às previsões A, C e R.

| Gabarito | X | Y |
|---|---|---|
| A | (2, 0, 0) | (1, 1, 0) |
| C | (1, 1, 0) | (0, 2, 0) |
| R | (0, 0, 2) | (0, 1, 1) |

- **X** soma `1 + 1 + 1 + 0 + 1 + 1 = 5` acertos. Acurácia `100 × 5/6 ≈ 83,33%` após arredondamento. Tempo acumulado `2 + 3 + 1 + 2 + 3 + 4 + 3 = 18 s`. Tempo por rodada `18/6 = 3,00 s`. Custo por rodada `R$ 0,36/6 = R$ 0,06`.
- **Y** soma `1 + 0 + 1 + 1 + 1 + 0 = 4` acertos. Acurácia `100 × 4/6 ≈ 66,67%` após arredondamento. Tempo acumulado `2 + 2 + 3 + 2 + 3 + 3 = 15 s`. Tempo por rodada `15/6 = 2,50 s`. Custo por rodada `R$ 0,30/6 = R$ 0,05`.
- **Diferença** de `100 × (5 − 4)/6 ≈ 16,67` pontos percentuais após arredondamento. Subtrair os percentuais já impressos daria 16,66 e mudaria a última casa. A consistência é indefinida para ambos, pois não há pares de rodadas planejadas.

Entre duas configurações, nenhuma tem acurácia maior que X e uma supera Y. Portanto os postos descritivos são `1 + 0 = 1` e `1 + 1 = 2`. No gráfico correspondente, as alturas das barras em porcentagem seriam `500/6` e `400/6`, a partir de zero. Se X03b também tivesse sido interrompida externamente, X teria quatro acertos conhecidos, um erro e uma ausência. Os limites seriam `100 × 4/6` e `100 × 5/6`, sem posição oficial para X.

**Conclusão permitida.** Nesta lista fictícia, X acertou um chamado a mais e consumiu três segundos adicionais no total. O desenho não estima desempenho futuro, efeito isolado de um modelo ou superioridade na população de suporte. Não há classificação oficial.

### G.4. Caminho inverso de uma saída

Nesta edição fictícia `SUP-1/e1`, a coorte contém X e Y. As chaves abaixo apontam para o caso de G.1 e a tentativa de G.2, independentemente da ordem das linhas. A regra `SUP-1/r1` aplica H3.2 e H6.3 desta revisão. Cada acerto compara a saída com o gabarito pelo ID do caso.

| ID de saída | Contribuições | Operação exata | Apresentação |
|---|---|---|---|
| `D-XY` | `A-X` e `A-Y` | `100 × (5/6 − 4/6)` | +16,67 p.p. |
| `A-X` | X01, X02, X03b, X04, X05, X06 | `100 × (1+1+1+0+1+1)/6` | 83,33% |
| `A-Y` | Y01, Y02, Y03, Y04, Y05, Y06 | `100 × (1+0+1+1+1+0)/6` | 66,67% |
| `T-X` e `C-X` | As seis tentativas de `A-X` e X03a, vinculada a X03b por I1 | `(17+1)/6` e `0,02 × 18/6` | 3,00 s e R$ 0,06 |
| `T-Y` e `C-Y` | As seis tentativas de `A-Y` | `15/6` e `0,02 × 15/6` | 2,50 s e R$ 0,05 |

I1 exclui X03a apenas da pontuação, conserva 1 s e R$ 0,02 e mantém uma única rodada X03. Arredondar uma vez ao centésimo mais próximo, após a operação, com metade exata para o par. Para este quadro de pares a diferença é descritiva e a inferência é inaplicável.

### G.5. Duas fichas fictícias de controle

Estes exercícios são independentes de SUP-1. Os códigos, datas, julgamentos e comprovantes são inventados. Não registram pessoas habilitadas ou operações reais.

**Arbitragem J1.** Regra r1, maioria após voto individual, com divulgação de todas as alternativas defensáveis. Em 01/06/2026 UTC, a ordem de chamada fictícia 1, 2, 3 resultou em U, V e W, externos, distintos e sem participação no estudo ou interesse declarado. Declarações negativas v1 às 08h e confirmações sem mudança às 08h55 para U e V, 09h15 e 09h35 para W, antes do voto e da arbitragem. O editor desimpedido E1 conferiu cada declaração antes do respectivo ato e registrou a habilitação. Sem crédito, pressão, recusa ou substituição. Nos itens 1 a 4, U votou A, C, A, C às 09h e V votou A, C, A, C às 09h05. Sem divergência, W não votou nesses itens. A referência consensual A, C, A, C dá dois acertos a cada braço (P sempre A e Q sempre C). Nos itens 5 e 6, pedidos duplos sem prioridade explícita, r1 admite classificar pelo primeiro pedido (acesso) ou pela providência final (cobrança).

| Item | U, 09h | V, 09h05 | W, 09h20 | Decisão de W, 09h40 | Saídas P e Q |
|---|---|---|---|---|---|
| 5 | A, primeiro pedido | C, providência final | A, primeiro pedido | A por maioria, C ainda defensável | A e C |
| 6 | A, primeiro pedido | C, providência final | C, providência final | C por maioria, A ainda defensável | A e C |

Cada um viu somente textos e rubrica ao votar. W recebeu os votos anteriores e seus motivos sem indicação de autoria às 09h30. O curador fechou a referência às 09h45 e revelou identidades e respostas a U, V e W às 10h. A referência fechada A,C dá 3/6 a cada braço. A,C e C,A empatam, A,A dá 4/6 contra 2/6 e C,C dá 2/6 contra 4/6. A diferença pode ir de −33,33 a +33,33 p.p. Sem vencedor incondicional. Para uma saída já julgada por serviço, por exemplo `J2/v1 = C` contra C, a regra de igualdade recupera 1 offline. Sem prova independente dos controles de H2.2, a soma não valida o juiz.

**Ondas O1.** Para P e Q, o plano r1 em 01/06/2026 às 08h UTC reserva 01–08 por braço, um caso por ID. 01–04 são devidos. 05–08 só se tornam devidos se o saldo comum às 12h cobrir oito unidades, uma por tentativa adicional de cada braço. Às 12h, o responsável pela coleta R1 registrou em B1 o saldo comum zero e a decisão de não ativar 05–08 nos dois braços antes de encerrar a coleta. O alvo são as ondas abertas. Cada ID iniciado custou uma unidade.

| IDs do teto | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 |
|---|---|---|---|---|---|---|---|---|
| P | 1 | 1 | 1 | 1 | R | R | R | R |
| Q | 1 | 1 | 1 | 0 | R | R | R | R |

R é reserva inativa sem tentativa. Cada braço tem teto 8, quatro inativas, quatro devidas, quatro pontuadas, custo 4 e cobertura 4/4. Neste recorte P tem 100% e Q tem 75%, postos descritivos 1 e 2 se elegíveis. Num **outro plano**, com os oito obrigatórios desde o início e a mesma coleta, as quatro células R de cada braço passam a ausentes sem tentativa. Cobertura 4/8 e gasto observado 4 por braço. Limites de P de 50% a 100% e de Q de 37,50% a 87,50%, sem ponto ou posto oficial. Em uma variante desse plano obrigatório, sem a restrição de saldo de B1, P05 sofre interrupção externa comprovada antes da saída, sem reposição válida. P tem uma ausência após tentativa e três sem tentativa, cinco tentativas e gasto observado 5. Q continua com quatro ausências sem tentativa e gasto 4. Os limites não mudam. O protocolo determina qual plano se aplica.

### G.6. Falha em item sem gabarito

Exemplo fictício com dois casos de mesmo peso e uma rodada obrigatória por braço e caso, sem reposição. A tarifa fictícia é de uma unidade monetária por segundo. Todas as tentativas terminaram e foram medidas.

| Caso | Gabarito comum | X | Y |
|---|---|---|---|
| 1 | A | A em 2 s | C em 4 s |
| 2 | Nenhuma referência defensável | Limite próprio de 6 s | Limite próprio de 6 s |

Cada braço tentou 2/2 e pontuou 1/2. Há uma ausência após tentativa em cada braço, nenhuma sem tentativa. Para X os extremos são `(1 + 0)/2` e `(1 + 1)/2`, de 50% a 100%. Para Y são `(0 + 0)/2` e `(0 + 1)/2`, de 0% a 50%. Nenhum recebe ponto oficial ou posto de acurácia. Não há pares. A cobertura de tempo e custo é 2/2 em ambos. X soma 8 s e 8 unidades, Y soma 10 s e 10 unidades. Por rodada devida são 4 s e 4 unidades para X, 5 s e 5 unidades para Y.

Mantendo as medições, trocar o segundo desfecho de um ou dos dois braços por classe válida, abstenção, saída inválida ou outra falha própria preserva essas contas enquanto faltar gabarito. Como controle, em outro exercício com gabarito A defensável no segundo item e os dois limites atingidos, ambos recebem zero nesse item. A cobertura de acurácia passa a 2/2, X obtém 50% e Y 0%. A elegibilidade para postos ainda depende de H6.3.

## H. Matriz de rastreabilidade

Cada linha remete ao dever da Constituição, ao procedimento e à prova por ato e edição. Exigir a prova indicada para o ato em exame. “Se” identifica uma condição adicional. Registrar inaplicabilidade com motivo. G é apenas ilustração. Em todo ato, aplicar C02 e C03 também aos substitutos. A matriz não dispensa a leitura dos artigos.

| Artigo | Procedimento | Evidência | Quem confere ou decide | Ação se faltar |
|---|---|---|---|---|
| [C01](CONSTITUTION.md#c01-missão-e-alcance) | H1.1–1.2, H6.3–6.4 | A e D com finalidade, origem, mandato anterior, ID e cronologia | Editor admite, publicador registra | Recusar admissão sem mandato. Manter BYOK separado conforme H1.1 |
| [C02](CONSTITUTION.md#c02-independência-e-interesses) | H1.1, H3.2, H6.4, H8.1 | A, C, D e E com declaração e confirmação por pessoa e ato. Se houver crédito, patrocínio ou pressão, termos, valores e resposta | Editor habilitado ou substituto | Impedir atuação sem declaração. Se omissão material posterior, afastar, reabrir atos e aplicar C08 |
| [C03](CONSTITUTION.md#c03-competências-e-impedimentos) | H1.1–1.3, H2.2, H4.3, H7, H8.1 | Mandatos, ordem, recusas, histórico, A e E. Se produto vinculado, externos. Se parecer disputado em divergência, novo revisor. Se recurso, julgador sem participação prévia | Titular desimpedido ou substituto designa, editor confere composição | Bloquear etapa, substituir e repetir ato incompatível. Redator não decide nem ratifica |
| [C04](CONSTITUTION.md#c04-protocolo-e-integridade) | H1.2, H2, H3.1, H5.1–5.2, H6.1–6.2 | A anterior e ID do ato de início, B, C e E, gatilhos e tentativas. Se emenda, versão e decisão | Autor e curador reconciliam, revisor confere, editor autoriza início | Impedir qualquer tentativa ou observação oficial sem autorização prévia. Recusar confirmação e posto comprometidos |
| [C05](CONSTITUTION.md#c05-evidência-e-limites-das-conclusões) | H2.2–2.4, H3, H4.3–4.4, H5.1, H6.1–6.3 | D e E por ID, referência e parecer de conteúdo, dimensionamento, controles, incerteza, dissenso e resposta. Se serviço, identidade suficiente | Revisor examina, autor responde, editor decide por alegação | Limitar atribuição ou rejeitar a conclusão, mesmo com soma correta |
| [C06](CONSTITUTION.md#c06-transparência-e-recálculo-público) | H1.2, H2.1, H4, H6.1–6.2, H6.4 | Inícios, datas, desfechos ou avisos, cobranças, A–E, pacote e memória integral por saída. G é ilustrativo | Curador prepara, revisor recalcula, publicador divulga, editor cobra e suspende | Se faltar divulgação, registrar cobrança e suspender postos vinculados. Sem recálculo, excluir números e postos dependentes |
| [C07](CONSTITUTION.md#c07-privacidade-e-custódia) | H5.3, H6.1, H8.1–8.2 | Direitos, minimização, canal reservado, B e C, teste de recuperação. Se retirada, F e recibos seguros inclusive das cópias | Curador e publicador contêm, editor avalia impacto | Interromper exposição imediatamente. Se a retirada impedir recálculo, perder a posição e aplicar C08 |
| [C08](CONSTITUTION.md#c08-classificação-e-suspensão) | H3, H4.3–4.4, H6–H8 | D, E, base, contrastes e vigência. Se selo, ficha H7. Se correção ou retorno, F, recálculo, novo parecer, decisão e conferência pública | Revisor confere, editor decide, publicador exibe | Suspender dependências e a coorte se alcance incerto ou base inválida. Rever cada selo. Sem prova de retorno, manter suspensão |
| [C09](CONSTITUTION.md#c09-contestação-resposta-e-recurso) | H1.1, H7, H8.1 | Ato e testes de D2, processo, extrato, ciências, prazos, decisão e execução. Se recurso, designação e contraditório. E e F conforme o ato | Editor ou substituto, julgador de recurso e publicador | Sem via testada, bloquear admissão, início e resultados oficiais e suspender classificações afetadas até reteste e H8.2. Reabrir se faltou oportunidade. Escalar atraso. Silêncio após oportunidade preserva o rito. Sem interposição, recurso inaplicável |
| [C10](CONSTITUTION.md#c10-errata-retratação-e-retirada) | H5.3, H6.1–6.3, H7, H8.1–8.2 | Mapa por saída, parecer independente E, F, antes e depois, avisos, destinos e efeito por selo | Autor mapeia, curador preserva o permitido, revisor examina, editor decide, publicador propaga | Manter aviso e suspensão. Sem parecer, bloquear correção definitiva, preservando proteção imediata |
| [C11](CONSTITUTION.md#c11-hierarquia-e-interpretação) | H1.3, A | Tabela de versões e correspondência. Se conflito, fundamento e impacto | Editor científico | Sem tabela, parar até regularizar. Se mudar medição ou decisão, suspender aplicação afetada e remeter a C12 |
| [C12](CONSTITUTION.md#c12-aprovação-emendas-e-transição) | H1.3, A e E | Processo público, parecer, relatório de equivalência item a item, aprovação, ratificação, publicação, vigência, transição e arquivo | Revisor independente confere, editor decide, titular habilitado ou substituto ratifica, publicador registra | Preservar regime anterior aplicável ou impedir vigência. Parecer isolado não prova equivalência e ratificação |
