# Relatórios EMFAL

Relatórios de desenvolvimento dos estudantes da Escola Municipal Francisca Alves (EMFAL).

- Entrada com o mesmo usuário e senha do Corretor EMFAL.
- Cada professor marca as opções do seu componente; o app junta tudo num relatório único do estudante.
- Aba Folhas: gera folhas em PDF com QR Code (uma por estudante) para o professor que prefere o papel: ele marca à caneta, escreve a consideração à mão e entrega à coordenação, que fotografa a folha no app; o app lê as marcações, mostra o recorte do texto escrito para digitar e salva no nome do professor (folha.js).
- Relatório pronto editável: a coordenação ou o professor corrige o texto na folha e toca em Salvar edição; a versão editada abre para todos que têm acesso ao estudante (aba Edicoes da planilha). Descartar edição volta ao texto montado pelos registros.
- Corrigir marcações: na tela do relatório, o botão "Corrigir <componente>" reabre o registro com as opções marcadas para trocar a que saiu errada. O professor corrige os próprios registros; a coordenação corrige qualquer um (inclusive os lidos das folhas), e o registro continua no nome do professor.
- Histórico do estudante: na aba Relatórios, ao tocar no nome do estudante aparecem todos os períodos e anos com registros ou relatório salvo, inclusive relatórios antigos importados (salvos como versão editada do período).
- Lado humano: seção "Vínculos, bem-estar e contexto de vida" (vínculos, bem-estar, situações de vulnerabilidade e ações de cuidado e de rede). O relatório abre com "Quem é o estudante", pelas potencialidades, chama o estudante pelo nome e fecha com uma frase de compromisso da escola.
- Informações reservadas: vulnerabilidade e ações de rede só entram na versão de uso interno. Na tela do relatório, "Para quem é o relatório" > Família ou outra instituição refaz o texto sem elas (essa versão não pode ser salva por cima da interna). Esses itens também não vão para a folha impressa.
- Para quem é o relatório: uso interno (completo, o único que pode ser salvo), família, saúde (pedido de avaliação), CRAS e Conselho Tutelar. Cada destino tem título próprio, inclui só o que cabe a quem recebe e fecha com um pedido claro (avaliação sugerida, acompanhamento da família, comunicação nos termos do art. 56 do ECA).
- Observações para encaminhamento: bloco fixo e obrigatório no Preencher para todos os professores. Em cada bloco de sinais (aprendizagem, atenção, linguagem, interação, regulação emocional, motricidade, reações sensoriais, visão e audição) o professor marca o que observa em aula ou "Não observo nenhum destes sinais". Ao marcar um sinal, informa frequência, desde quando, situações, o que ajuda e exemplo (obrigatório nos blocos 3 a 7); havendo sinal, o que a escola já tentou precisa de relato. A folha impressa (versão 3 do QR Code) traz os mesmos blocos, com quadrinhos para sinais, frequência e desde quando e linhas para o texto à mão; o app mostra o recorte de cada bloco para a coordenação digitar e aponta bloco sem resposta. Só folhas impressas antes da versão 3 ficam dispensadas dessa parte. O texto mostra quantos professores viram cada sinal, contando também os que responderam "Não observo", e a seção só entra no relatório se algum sinal foi marcado.
- Dados complementares na tela do relatório: data de nascimento (idade), faltas e dias letivos (percentual de ausência), trajetória escolar, resultados de avaliações, responsável, quem pediu, avaliação sugerida, autorização da família para o contexto familiar na versão da saúde e assinaturas da coordenação e da direção com matrícula.
- Aviso de termos diagnósticos (TDAH, autismo, dislexia etc.) na consideração do professor e nas observações: a escola descreve, o diagnóstico é do profissional de saúde.
- Folhas impressas nas versões 1 e 2 do QR Code continuam sendo lidas com o layout delas.
- Os registros ficam numa planilha do Google Drive da escola, nunca neste repositório.

Endereço: https://emfalped-source.github.io/relatorios/

## Salvamento automático (15/12/2026)

- Preencher: o que o professor marca ou escreve vai para o servidor sozinho, 2 segundos depois da última mudança. Antes de enviar, fica guardado no aparelho; sem internet, sobe quando a conexão volta, e ao reabrir o estudante o app recupera o que não tinha ido.
- Enquanto faltar bloco obrigatório, a parte fica guardada só no aparelho e vai para o servidor quando estiver completa.
- Folha lida pela câmera continua esperando o professor conferir e tocar em Salvar.
- Relatório: o texto digitado na folha é salvo sozinho como edição. Trocar o/a ou a data só salva sozinho se a folha já tem edição (para não congelar o texto sem querer).
