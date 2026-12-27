# HANDOFF: DIRETRIZES v2.0 E FASEAMENTO - 27/12/2026
## Estado: COLETÂNEA 3 PROGRAMADA (27/12 18:00) | PLANO DE JANEIRO DEFINIDO | NOITE 1: AGENDADO_21H30 | NOITE 2: EM_PRODUCAO

### O QUE FOI CONCLUÍDO DESDE O HANDOFF DE 26/12
1. **Cirurgia das 5 linhas:** concluída na v3 (`D:\Refugio-Alinhamento\producao\salmos_cantados_03_v3\salmos_cantados_03_v3.mp4`). Medida do portão nas 5 linhas: de −0,05 a +0,05 s. O corte de 15,833 s e o arquivo de marcações do Suno citados no handoff anterior não existem no disco; a correção saiu do alinhador forçado.
2. **Portão de legendas:** veredito automático continua REPROVADO (20 linhas sinalizadas, julgadas corretas pelo ChatGPT). Status definido pelo Arquiteto e pelo Felipe: `APROVADO_PELO_ARQUITETO`. As 20 linhas estão em `Ops/reports/CANARIO_20_LINHAS.md`.
3. **YouTube:** v3 enviada como `BJx95wHnz7M`, Título A, capa A (`dormir71_capa_a_1280.jpg`), programada para 27/12/2026 às 18:00 (Brasília). O envio antigo `Vaw7rWm9mAs` foi excluído com autorização. Comentário fixado agendado para 18:10 (tarefa local; depende do PC ligado).
4. **Autópsia interna:** `Ops/reports/AUTOPSIAS_INTERRNA_REPORT.md` (Studio, 28/11 a 25/12) e `Ops/reports/ANALISE_CLIFF_RETENCAO.md`.
5. **Diretrizes v2.0:** `Ops/docs/DIRECTIVES_PRODUCTION.md` no repositório `refugio-ops`. Plano de janeiro no `CONTEXT.md`, seção 7.

### NOITE 1 DE 21 (SHORT CANTADO) - STATUS: `AGENDADO_21H30`
- **Ativo de Teste Ativo:** https://youtube.com/shorts/FkhZvOdkhTg (`video_id` `FkhZvOdkhTg`), enviado em 27/12 e programado para 27/12/2026 às 21:30 (Brasília), com o sim do Felipe ("Agenda 21:30"); privado até lá. Título: `Noite 1 de 21: A Paz que Guarda a sua Casa 🌙`.
- **O que é:** Short cantado em loop, 31,7 s, tomada 1 do Suno, imagem nova (Jesus na porta da casa à noite). Sincronia medida no MP4 final: cada frase aparece de 0,27 a 0,30 s antes de ser cantada. Arquivos em `D:\Refugio\noite1_cantada`; registro completo em `Ops/reports/ROTEIRO_NOITE1_21.md`.
- **Teste registrado:** seção 7 de `Ops/docs/DIRECTIVES_PRODUCTION.md` (v2.2, commit `1a723f9` no `refugio-ops`, enviado ao GitHub), com as ressalvas no fim do arquivo.
- **Em volta da publicação:** post da Comunidade programado no YouTube para 27/12 às 21:45 ("A Noite 1 começou. Entregue a chave da sua casa a Deus. 🌙" + link do Short); o endereço do post só existe depois que ele sair. Comentário fixado: tarefa local `noite1-comentario-fixado-27-12` às 21:35 (depende do PC ligado e do app aberto), que também confere a página pública e o post e registra em `Ops/reports/ROTEIRO_NOITE1_21.md`.
- **Referência do falado (lida no Studio em 27/12):** nos 11 Shorts de oração falada, curva de retenção aos 30 s com mediana de 113,9% (9 de 11 acima de 70%) e conversão de 2,65% (360 inscritos em 13.578 visualizações). Tabela em `Ops/reports/AUTOPSIAS_INTERRNA_REPORT.md`.
- **Não existe:** o Short falado da Noite 1 (braço de comparação) e o longo da Noite 1.

### NOITE 2 DE 21 - STATUS: `EM_PRODUCAO`
- **Feito:** roteiro e prompt do Suno em `Ops/reports/ROTEIRO_NOITE2_21.md` (versão recomendada: Salmo 23:2-3; versão com o Salmo 126:5-6 sugerido pelo Arquiteto também está lá).
- **Não feito:** nada gerado, baixado ou montado. A geração (10 créditos, 2 downloads) e a imagem dependem do sim do Felipe, com a escolha da passagem. A meta de MP4 até 28/12 às 15h e o agendamento para 02/01 às 21:30 dependem disso.
- **Radar:** o arquivo `config/radar_logic.yaml` não existe. O Radar (`monitor.py`, pasta `monitoramento` do Codex) coleta 20 canais concorrentes pelo feed público e não inclui o canal Refúgio: nenhum vídeo nosso está no `seed.json` nem no `estado.json`, nem este nem a Coletânea 3. Vídeo privado não aparece em coleta pública. Os dados do próprio canal vêm da API (`audiencia.py`), que está recusando o acesso (`invalid_grant`, no relatório de 24 h de 27/12) até o Felipe renovar a autorização.

### ESTADO DA OPERAÇÃO
1. **Rank 1 (Salmos Cantados):** em "Cirurgia Final", com o "Patch dos 3 Segundos" definido. A Coletânea 3 sai hoje sem o patch; ele vale para as exportações seguintes.
2. **Rank 2 (Orações Faladas):** reposicionado para a "Série 21 Noites" a partir de 02/01.
3. **Mudança de plano:** 18 vídeos mensais a partir de 01/01 (10 Shorts da série, 2 longos de Salmos Cantados, 4 longos de oração falada, 1 louvor autoral, 1 hino antigo), contando com o plano Creator do ElevenLabs.
4. **Diretrizes ativas:** `DIRECTIVES_PRODUCTION.md` (v2.2), 6 Regras de Ouro e a seção 7 (experimento cantado x falado).

### FASEAMENTO DE RECURSOS
- **Fase 1, "O Ponte" (27/12 a 31/12):** ElevenLabs Starter + Suno. A/B do "Patch do Verso" (Salmo 91), teasers da Série 21 Noites, Suno Speech em curiosidades bíblicas.
- **Fase 2, "O Escalamento" (01/01 em diante):** ElevenLabs Creator + Suno + Kling. Lançamento da Série 21 Noites, A/B de vozes nos Shorts de oração, produção do "Híbrido".

### ABERTO E NÃO VERIFICADO
- **Gasto:** nenhuma compra nem consumo de créditos está autorizado pelo Felipe. A Fase 2 depende de ele aprovar os planos pagos.
- **Diretrizes:** o arquivo traz no fim um bloco de ressalvas. Pontos sem lastro nos dados: o "anti-cliff" (hipótese ainda não testada; a retenção medida está no normal do YouTube ou acima), os 4,2% de conversão, o limite de 6 LU, os números de 3.800 views em 72 h e 500 em 12 h, e a regra de título contra "gênero".
- **Portão de legendas:** segue dando alarme falso depois de pausa no canto; não foi corrigido. Com 18 vídeos por mês, a conferência de sincronia ainda depende de arbitragem manual.
- **Saldos:** lidos nas contas em 27/12: Suno 2.990 créditos (depois de 10 da voz falada e 10 do cantado) e 50 downloads; ElevenLabs 136 créditos (Starter, renova em 04/01). Kling não conferido.
- **Pós-publicação da Coletânea 3:** só existe depois das 18:00; o resultado vai para `Ops/reports/RESUMO_DE_ENTREGA.md`.

### PRÓXIMOS PASSOS (ORDENADOS)
1. **Felipe:** escolher a passagem da Noite 2 e autorizar a geração no Suno. **Claude:** ler a Noite 1 em 24 h e 72 h contra a referência do falado.
2. **Claude:** registrar o A/B do "Patch do Verso" antes de produzir (hipótese, comparação, única mudança, métrica, prazo, teto de custo, regra de parada).
3. **Operador:** decidir os planos pagos da Fase 2 e qual padrão de título vale para o longo de oração.
4. **Claude:** conferir a página pública da Coletânea 3 depois das 18:00.
