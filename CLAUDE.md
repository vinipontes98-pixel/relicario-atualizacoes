# Relicário: regra fixa de publicação

Esta regra foi dada pela pessoa dona do projeto em 28/12/2026 e vale para qualquer conversa. Ela não é programadora: explique tudo em português simples. Só ela muda esta regra.

## NADA VAI PARA OS USUÁRIOS SEM TESTE NO PC DELA E SEM O APROVADO DELA

Vale para toda versão, inclusive correção pequena, mudança visual e urgência. Quem instala e testa no PC é o Claude, não a pessoa.

### A) Preparar

1. Faça a mudança e rode os testes do projeto (`npm test`) no seu ambiente. Não use os testes do GitHub e não os ligue de novo.
2. Publique a versão só como CANDIDATA (`candidata.json`). Não mexa em `ultima.json` nesta etapa.
3. Junte mudanças pequenas numa versão só. Evite lançar várias no mesmo dia.

### B) Instalar e testar no PC (o Claude faz tudo)

1. A pessoa já tem uma pasta de teste no PC. Procure entre as pastas conectadas à conversa. Só pergunte qual é se não achar ou se houver mais de uma possível.
2. Copie a candidata para essa pasta e instale lá dentro. Confira que o arquivo é exatamente o da candidata (tamanho e SHA-256).
3. Use dados separados. Não mexa no Relicário que a pessoa usa no dia a dia, nem nas configurações, contas, notas ou histórico dela. Se algum passo puder afetar esse app, pare e avise antes.
4. Rode o `tools/rodar-testes.cmd` no PC e leia o resultado você mesmo. Não peça para a pessoa rodar nem para mandar arquivo.
5. Abra o app e confira com fotos da tela:
   - ele abre e mostra a versão certa;
   - as nove abas carregam, sem erro nem texto cortado;
   - avaliar um item com Ctrl+D, usando a janela de jogo falsa dos testes;
   - cada mudança da versão;
   - a atualização da versão publicada para a candidata, feita na pasta de teste;
   - fechar e abrir de novo.
6. Se der erro, corrija, gere uma candidata nova, com outro número de versão, e repita tudo do começo.
7. Ao terminar, feche o que você abriu e deixe a pasta de teste pronta para a próxima vez.

### C) Limites

- Não clique, não jogue e não envie comandos dentro do Path of Exile 2 de verdade. As regras do jogo proíbem automação e a conta pode ser punida. Use só a janela de jogo falsa.
- Não abra, copie nem leia a chave privada de assinatura.
- Não desligue antivírus nem outra proteção do Windows. Se o Windows bloquear algo ou pedir permissão de administrador, pare e diga o que apareceu.
- Se não conseguir acessar o PC, diga exatamente o que ligar ou permitir. Não pule o teste e nunca diga que testou se não testou.

### D) Mostrar e esperar

1. Mande uma tabela simples (o que testou, passou ou falhou), as fotos principais e o que NÃO deu para testar, com o motivo.
2. Se a mudança for no controle ou por cima do jogo real, diga o que a pessoa pode conferir em menos de 1 minuto.
3. Depois PARE e espere. Teste que passou não é aprovação.
4. Só libere quando a pessoa escrever na conversa: APROVADO e o número da versão (exemplo: APROVADO 1.24.0). "Ok", "pode fazer", "manda" ou "publica" não valem. Se ela disser algo assim, peça a frase.
5. A aprovação vale só para aquele pacote exato. Se mudar qualquer coisa, gere um número novo e teste tudo de novo.

### E) Liberar

1. Libere o mesmo pacote testado, sem montar de novo.
2. Baixe `ultima.json` e o pacote pelo endereço público, confira tamanho e SHA-256 e avise que está no ar.
3. O app não volta para uma versão menor. Se algo der errado depois de liberado, a saída é uma versão com número maior, que passa por esta mesma regra.

## Neste repositório

- Ele é público: não coloque aqui código do app, chaves nem dados de ninguém.
- `candidata.json` é a versão em teste; `ultima.json` é a que os apps instalados recebem. As duas são gravadas pelo programa de publicação do projeto, nunca à mão.
- Os endereços dos arquivos não podem mudar: os apps instalados dependem deles.
- Reescrever o histórico do Git só com autorização separada da pessoa, depois de explicar o risco e fazer uma cópia de segurança.
