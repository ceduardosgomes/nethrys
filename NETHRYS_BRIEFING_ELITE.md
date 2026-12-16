# NETHRYS — BRIEFING DE CONSTRUÇÃO (VERSÃO QUE VALE)
# Substitui qualquer briefing anterior. Se este arquivo contradisser o antigo, vence este.
# Idioma das instruções: português.
# Idiomas do site: inglês, português e espanhol. Os três completos. Nenhum pela metade.
# Data: 16 de dezembro de 2026.
# Uso: colar este arquivo inteiro como primeira mensagem numa janela nova do Grok Build.
# O construtor decide o que já está decidido aqui. Não pergunta. Não oferece opção de cor,
# headline ou idioma. Constrói a prévia até o teste da seção 12 passar.

================================================================================
0. COMO USAR
================================================================================

0.1 Este arquivo é ordem de execução, não uma lista de ideias.
    A janela nova entrega o site navegável na prévia, com as três línguas
    e todas as rotas, no mesmo ciclo de trabalho. Não entrega “a base”.
    Não espera “prossiga”.

0.2 Pronto significa
    - A prévia abre em inglês por padrão e o seletor troca para português
      e espanhol sem recarregar um site diferente no espírito.
    - O primeiro viewport diz, na língua da página, que a firma acha o que
      um estranho já consegue ver num site e fecha isso.
    - A ação principal pede a análise passiva gratuita.
    - Existe uma amostra de relatório marcada como amostra, não como cliente.
    - Existe a página do conserto pago, que é o produto.
    - Não há grade de logos de ferramenta.
    - Não há número, logo de cliente, porcentagem ou case inventado.
    - Não há IP escolhendo idioma.
    - Mobile a 390 px não estoura na horizontal.
    - O texto não parece e-mail de extorsão.

0.3 O que este arquivo revoga do briefing antigo
    - “The report is not the work” deixa de ser o título. O relatório
      filtrado é a porta. O produto é o conserto.
    - A firma não se apresenta mais como prática que recusa relatório.
      Recusa o PDF cru de scanner. Entrega um relatório curto, lido por
      gente, e cobra para fechar.
    - Inglês exclusivo acaba. Entram português e espanhol.
    - “Não haverá formulário” acaba. Há um formulário curto de pedido,
      com autorização. O site não executa varredura nenhuma.
    - Continua valendo: sem logos falsos, sem Fortune 100, sem escudo,
      sem capuz, sem castelo, sem desenho geométrico no lugar de conteúdo,
      sem menção a polícia ou cargo público, sem preço inventado de
      prateleira, sem “parceiros” Acunetix.

0.4 Ordem de leitura do construtor
    1. Seção 1, o negócio real.
    2. Seção 2, quem chega e o que precisa acontecer.
    3. Seção 3, idioma.
    4. Seção 4, a oferta gratuita e a oferta paga.
    5. Seção 5, o que é permitido dizer sobre IA.
    6. Seção 6, arquitetura e texto. O texto das três línguas é para usar,
       não para “melhorar”.
    7. Seção 7, visual.
    8. Seção 8, amostra de relatório.
    9. Seção 9, formulário, autorização, o que o site não faz.
    10. Seção 10, acesso, performance, SEO.
    11. Seção 11, rubrica. Item falho se corrige antes de declarar pronto.
    12. Seção 12, teste de aceite.

================================================================================
1. O NEGÓCIO
================================================================================

1.1 Nome
    Nethrys. E-mail: contact@nethrys.com. Não sugerir outro nome.

1.2 O que se vende
    Conserto de vulnerabilidade em site. O cliente é o dono, ou alguém
    autorizado por ele, preocupado com o próprio site estar exposto.
    Não é antivírus. Não é SOC. Não é plataforma SaaS. Não é fábrica de
    PDF de scanner. Não é resposta a incidente de Estado. Não é pentest
    de caixa preta anunciado como invasão.

1.3 As duas ofertas, nesta ordem de importância
    Produto: verificar e corrigir o que está exposto no site.
    Porta: análise passiva gratuita, só do que já é público, só com
    autorização, com relatório curto filtrado por pessoa.
    Se a página fizer a porta parecer o produto, a construção falhou.

1.4 O que a análise gratuita é
    Leitura do que um estranho já alcança sem credencial e sem atacar:
    o que a página, os cabeçalhos e os nomes públicos deixam ver.
    Exemplos de assunto, sem transformar o site num manual: caminho de
    admin esquecido, componente velho anunciado no próprio HTML, arquivo
    de configuração citado em público, formulário ou checkout exposto de
    um jeito óbvio. O relatório diz o que parece real, o que é ruído, e
    o que o conserto faria.
    A análise gratuita não explora, não testa login, não envia payload,
    não altera produção, não usa scanner ativo, não promete lista completa,
    não declara o site seguro.

1.5 O que o conserto é
    A pessoa autoriza. A Nethrys confirma o que é real, corrige ou fica
    ao lado de quem corrige, e devolve o registro: o que mudou, como foi
    conferido de fora, o que ficou de propósito sem ação.
    Não há garantia de zero incidente. Não há “site blindado”.

1.6 Como o cliente chega
    Em geral por um e-mail sobre o próprio site. Ele abre a página
    desconfiado, com pressa, comparando com mensagem de golpe.
    A primeira tela tem de parecer a continuação desse e-mail: fala do
    site dele, não de um apocalipse, e oferece um próximo passo sóbrio.
    Também chega gente que não recebeu e-mail e quer pedir a análise.
    Os dois caminhos caem no mesmo formulário.

1.7 O que não se diz
    - Que o site dele já foi invadido.
    - Que ele tem 24 horas.
    - Que a Nethrys “usa as dez ferramentas mais famosas”.
    - Que Acunetix, Burp, Nessus, Qualys ou qualquer outro são parceiros.
    - Que há clientes Fortune, porcentagem, ou “empresas líderes”.
    - Que inteligência artificial da Nethrys protege o site.
    - Que se encontra tudo.
    - Que polícia, perícia ou cargo público respaldam a firma.
    - Preço de prateleira. O conserto não é idêntico de um site para outro.
      A página diz que o limite e o preço vêm na resposta ao pedido.
      Não inventar “a partir de”.

1.8 Voz
    Seca, concreta, de escritório. Sem ponto de exclamação. Sem emoji.
    Sem seamless, robust, cutting-edge, next-gen, holistic, empower,
    world-class, elite, military grade, peace of mind, fortress.
    A firma não se declara elite. O acabamento declara.
    Inglês americano simples. Português do Brasil, sem gerúndio de
    marketing e sem “você sabia que”. Espanhol neutro, sem gíria de um
    país só, tratamento “usted” na página (mais sério para dono de site
    que não se conhece).

================================================================================
2. QUEM CHEGA, E O QUE FAZ PEDIR O SERVIÇO
================================================================================

2.1 Persona
    Dono do site, fundador, ou alguém de marketing e engenharia em empresa
    pequena ou média. Não é um CISO de Fortune 100. Está preocupado, não
    está procurando uma plataforma. Quer saber se ignora ou se responde.

2.2 As perguntas dos primeiros dez segundos
    1. Isso é sobre o meu site ou sobre o medo em geral?
    2. O que eu recebo se eu pedir, em coisa concreta?
    3. Vocês vão invadir alguma coisa?
    4. Isso é golpe?
    5. Se for real, quem conserta?

2.3 O que converte, em ordem. O construtor não inventa outra alavanca.
    1. Especificidade. A página fala de site: admin esquecido, componente
       velho, checkout, formulário, arquivo público. Não fala de “ciber”.
    2. Impacto em linguagem de dono, quatro itens e não mais: dados de
       cliente, pagamento, site fora do ar, domínio mal visto pelo Google.
    3. Amostra do relatório na própria página, com uma linha marcada como
       ruído que não seria entregue. Isso separa a Nethrys de um scanner.
    4. Autorização visível. Sem a caixa marcada, não há pedido. Isso
       separa a Nethrys de quem varre o site dos outros no escuro.
    5. O conserto como passo seguinte, não como letra miúda.
    6. A seção de IA uma dobra abaixo, como motivo da pressa, nunca como
       hero. Ver seção 5. Sem número inventado. Sem robô.
    7. Um único verbo de ação: pedir a análise passiva.

2.4 O que não converte e está proibido
    - Contador de ataques.
    - Pop-up.
    - “Você já foi hackeado”.
    - Timer de escassez.
    - Faixa de logos de ferramenta ou de imprensa.
    - Depoimento fictício.
    - Chat “respondemos em minutos”.
    - Vídeo antes do texto.
    - Quiz de maturidade.

2.5 Ótica de golpe, regra de ouro
    E-mail de vulnerabilidade mais página assustadora é o formato que as
    pessoas apagam. O site faz o oposto: tom baixo, autorização, amostra,
    e o trabalho pago é fechar o furo. Se um trecho puder ser lido como
    ameaça, ele sai.

================================================================================
3. IDIOMA — NÃO USAR IP
================================================================================

3.1 Decisão fechada
    Três línguas: inglês (en), português (pt), espanhol (es).
    Inglês é o padrão quando o navegador não pede pt nem es.
    Detecção pelo IP está proibida. IP erra em VPN, viagem, país com mais
    de uma língua e empresa cujo dono não mora onde o pacote sai.
    Fonte: a prática correta é URL explícita, escolha guardada, e idioma
    do navegador (Accept-Language / navigator.languages). IP, no máximo,
    serviria a moeda e data, e este site não tem moeda.

3.2 Ordem dos sinais
    1. Se a URL é /pt/... ou /es/... ou /en/..., essa língua vence.
    2. Senão, se há uma escolha anterior guardada neste navegador, ela vence.
    3. Senão, o primeiro idioma do navegador que seja pt ou es. Qualquer
       variante pt-BR, pt-PT cai em pt. es-MX, es-ES, es-AR caem em es.
       en e o resto caem em en.
    4. O seletor EN PT ES fica visível no header em todas as páginas.
       Trocar grava a escolha e leva à mesma página na outra língua.
    5. Nunca se troca a língua sozinho depois que a pessoa escolheu.
    6. O e-mail comercial deve apontar para a URL da língua em que foi
       escrito (/en, /pt ou /es). O site não adivinha o e-mail.

3.3 Implementação
    Rotas de verdade:
        /en  /en/sample  /en/repair  /en/request
        /pt  /pt/amostra /pt/conserto /pt/pedido
        /es  /es/muestra /es/reparacion /es/pedido
    A raiz / redireciona segundo a regra 3.2, sem loop.
    O seletor não é um nome de país e não é uma bandeira. São as letras
    EN, PT, ES. Bandeira erra (português não é só o Brasil na mente de
    quem lê bandeira, e espanhol não é um país).
    Cada página traduzida tem o mesmo sentido. Não se resume pt nem es.
    title e description existem nas três línguas.
    html lang muda com a rota: en, pt, es.
    hreflang alternates para as três, mais x-default em inglês.

3.4 O que não fazer
    - Site em inglês com botão “traduzir” do navegador como plano.
    - Misturar línguas na mesma página.
    - Tradução automática visível, com frase torta. O texto abaixo é o
      texto. Se uma frase não estiver aqui, não se inventa marketing novo;
      traduz-se o sentido da frase inglesa correspondente no mesmo tom.

================================================================================
4. OFERTA — PORTA E PRODUTO
================================================================================

4.1 Frase de posição, uso interno
    Nethrys finds what a stranger can already see on a website and closes it.
    The free step is a passive look and a short human report.
    The paid step is the repair.

4.2 Análise gratuita — limites que aparecem na página, não só no briefing
    - Só o que já é público.
    - Só com a caixa de autorização.
    - Só de quem declara ser dono ou estar autorizado.
    - Relatório curto. O que parece real, o que foi descartado como ruído,
      e o que o conserto faria.
    - Não é scanner ativo. O nome Acunetix não aparece. Nenhum nome de
      ferramenta aparece.
    - Não é autorização para explorar.
    - Não promete cobertura total.
    - Não diz que o site está seguro se nada grave aparecer. Diz que nada
      grave apareceu no que era público.

4.3 Conserto — o que a página deixa claro
    - Começa depois do relatório, se a pessoa quiser.
    - Confirma o que é real antes de mudar produção.
    - Corrige ou acompanha quem corrige.
    - Devolve registro: mudança, conferência de fora, o que ficou.
    - Preço e prazo nascem nessa conversa, porque os sites não são iguais.
    - Não há slot falso, não há “apenas 2 vagas”.

4.4 Formulário, campos e nada mais
    - URL do site.
    - E-mail.
    - Caixa obrigatória, desmarcada por padrão: a pessoa declara que é a
      dona ou está autorizada a pedir uma análise passiva daquele site.
    - Campo opcional de uma preocupação, curto.
    Sem telefone, sem cargo, sem orçamento, sem “como nos achou”, sem
    anexo, sem lista de funcionários.
    O site não varre ao clicar. O pedido fica registrado para resposta
    humana. Na prévia, se não houver backend de verdade, o envio abre o
    e-mail com os campos preenchidos no corpo e no assunto, e a tela diz
    que o pedido não dispara análise automática. Não simular um scan com
    barra de progresso. Isso seria mentira e parece golpe.

4.5 Assunto do e-mail
    EN: Passive review request
    PT: Pedido de análise passiva
    ES: Solicitud de revisión pasiva

================================================================================
5. IA — UMA SEÇÃO, NÃO O HERÓI
================================================================================

5.1 O que aconteceu no mercado, para o construtor não inventar
    Novembro de 2026: o Google Threat Intelligence Group descreveu operação
    em que um agente escreveu e disparou exploit sem pessoa no ciclo, em
    falha já conhecida de aplicação web, comparando o código antes e depois
    do patch. A mecânica do ataque não mudou: credencial vazada e sistema
    sem correção. Mudou a velocidade e a escala.
    16 de dezembro de 2026: a OpenAI descreveu um método em que o modelo
    lê o estado do alvo no meio da exploração e muda o caminho. No relato
    público, um exploit convencional falhou de forma consistente numa falha
    de NGINX e o modelo obteve execução em todos os ensaios relatados.
    Fontes para o construtor não distorcer: Help Net Security, 17 de
    novembro de 2026, sobre o GTIG; CSO Online, 16 de dezembro de 2026,
    sobre a OpenAI. Não copiar infográfico de robô. Não usar número de
    artigo secundário que o briefing não repetiu aqui.

5.2 A única tese permitida na página
    O furo antigo do site deixou de ficar semanas à espera. A janela entre
    “está visível” e “alguém tenta” encolheu. Um relatório que ninguém
    corrige é o buraco. O trabalho da Nethrys é fechar.
    Não dizer que a Nethrys usa IA para defender. Não dizer que a Nethrys
    impede ataque de IA. Não dizer “ataques cresceram X%”. Não colocar
    robô, cérebro, chip ou matriz.

5.3 Onde entra
    Depois do impacto em linguagem de dono e antes do formulário, ou na
    página do conserto, uma seção curta. Nunca no h1. Nunca no kicker.
    Nunca como contador.

================================================================================
6. ARQUITETURA E TEXTO
================================================================================

O construtor usa o texto abaixo. Pode quebrar linha. Não muda o sentido.
Não acrescenta seção de blog, time, carreira, preço, parceiros ou FAQ longo.

6.1 Rotas
    en: /en  /en/sample  /en/repair  /en/request
    pt: /pt  /pt/amostra /pt/conserto /pt/pedido
    es: /es  /es/muestra /es/reparacion /es/pedido
    / redireciona.
    404 na língua da última escolha, ou em inglês.

6.2 Menu, igual nas três
    Wordmark Nethrys leva à home da língua atual.
    Links: Sample/Amostra/Muestra, Repair/Conserto/Reparación,
    e o botão Request the review / Pedir a análise / Pedir la revisión
    para a página de pedido.
    Seletor EN PT ES à esquerda do botão ou logo após o wordmark, sempre
    visível. No mobile o seletor não some.

6.3 Rodapé, igual em toda página daquela língua
    Nethrys
    Uma linha: o que é.
    Links das três páginas e o e-mail.
    Sem rede social. Sem “desde 2026” como tradição. Copyright 2026 se
    houver ano, nada além disso.

--------------------------------------------------------------------------------
6.4 INGLÊS — HOME /en
--------------------------------------------------------------------------------

Kicker:
    Website vulnerabilities

H1:
    We close what a stranger can already see.

Lead:
    Nethrys looks at the public surface of a website, writes a short report
    of what is real, and repairs it. The look is free. The repair is the work.
    We do not run an attack to produce the free report.

Primary:
    Request a passive review

Secondary:
    See a sample report

Bloco “What the owner actually risks”, quatro itens, sem ícone:
    Customer data left where it can be taken.
    A payment page that can be changed or watched.
    The site going down on a day it needed to sell.
    The domain getting a bad name with Google and with customers.

Título do bloco:
    Four consequences. Not a catalog of fear.

Seção amostra, resumida, com link para /en/sample:
    Título: What the free report contains
    Três linhas:
        What looks real, with the public trace.
        What we threw away as noise.
        What the repair would change.
    Linha de corte:
        A raw scanner PDF is not a report. We do not send one.

Seção IA:
    Título: The old hole is no longer patient.
    Corpo:
        The weakness in an old plugin used to sit. It does not sit the way
        it did. In 2026, public research from Google’s threat team and from
        OpenAI showed attackers using models to write and adapt exploits
        against flaws that were already known. The break-in is not new.
        The window is shorter. A report no one repairs is the hole.
        Closing it is the work.

Seção duas ofertas:
    Título: Two steps. Do not confuse them.
    Free — A passive look at what is already public. A short report.
            No exploit. No login test. No change to the site.
    Paid — We confirm what is real and we close it, or we stand next to
           the person who does. You receive a record of the change and of
           the check. Scope and price come back with the reply, because
           sites are not identical.

Fecho:
    Título: If you own the site, ask for the look.
    Linha: If you do not own it, do not ask. We will refuse.
    Ação: Request a passive review

--------------------------------------------------------------------------------
6.5 INGLÊS — SAMPLE /en/sample
--------------------------------------------------------------------------------

Kicker: Sample

H1: A specimen. Not a client.

Lead:
    This is the shape of the free report. The names are invented. The
    judgment is the judgment we actually make: keep what matters, drop
    the noise, say what the repair would do.

Tabela, título da tabela: Specimen, not a client.

Linha 1
    Public trace: An admin path still linked from an old page.
    Why it matters: It sits in front of the orders.
    Judgment: Real enough to close.
    Repair: Remove it or put a real gate on it. Check from outside.

Linha 2
    Public trace: A component name and an old version in the page source.
    Why it matters: That version is the kind now tried within hours of a
    public write-up.
    Judgment: Real enough to close.
    Repair: Update it, then confirm the old version is gone.

Linha 3
    Public trace: A generic mail-server note from a commodity scan.
    Why it matters: It does not touch the site, the orders, or the data.
    Judgment: Noise. It would not be in the report.
    Repair: None.

Linha 4
    Public trace: A payment script loaded from a host the site no longer uses.
    Why it matters: A customer can be sent somewhere else.
    Judgment: Real enough to close.
    Repair: Remove the script. Place one real order as a check.

Abaixo:
    The free report stops here. It does not include a working exploit,
    a stolen password, or a promise that nothing else exists.
    If you want the items marked “real enough” closed, that is the repair.

Ação: Request a passive review

--------------------------------------------------------------------------------
6.6 INGLÊS — REPAIR /en/repair
--------------------------------------------------------------------------------

Kicker: Repair

H1: The report is the door. The repair is the work.

Lead:
    After the free report, if you want the real items closed, we confirm
    each one and then we change the site. We ask before anything that
    touches production. Looking was not permission to edit.

Passos:
    01 Confirm
       We reproduce the public trace from outside. If it does not
       reproduce, it does not get closed, and it does not get billed as
       if it had.
    02 Close
       We edit, or we sit with the person who edits. The change is the
       smallest one that removes the path.
    03 Check
       Someone checks from outside the person who edited. The record says
       what changed, how it was checked, and what was left on purpose.

O que não está incluído:
    A guarantee that the site can never be broken.
    A long list of low findings to look busy.
    An ongoing retainer that is really a queue.
    A test of accounts, passwords, or customer data.

Preço:
    There is no public price. The reply states the boundary and the cost
    of that boundary. Identical menus would be a lie.

Seção curta de IA, pode repetir a tese em duas frases, não um artigo:
    Known flaws are being tried faster than they were. The repair is how
    you leave that window.

Ação: Request a passive review

--------------------------------------------------------------------------------
6.7 INGLÊS — REQUEST /en/request
--------------------------------------------------------------------------------

H1: Request the passive review.

Três linhas:
    Send the site and your email. We reply with the short report, or with
    a no.
    Checking the box is the authorization. Without it, there is no request.
    This page does not scan anything. A person reads the request.

Formulário: ver seção 4.4.
Caixa, texto exato:
    I own this website, or I am authorized by the owner to request a
    passive review of what is already public. I understand this is not
    permission to attack, test logins, or change the site.

Botão:
    Send the request

Nota sob o botão:
    Nothing is scanned when you press the button.

Se o envio for mailto, a tela seguinte não finge sucesso de servidor.
Diz:
    Your mail app should open with the request. If it does not, write to
    contact@nethrys.com with the site address and the authorization.

--------------------------------------------------------------------------------
6.8 INGLÊS — titles e descriptions
--------------------------------------------------------------------------------

/en
    title: Nethrys
    description: Nethrys finds what a stranger can already see on your
    website and closes it. The passive review is free. The repair is the work.

/en/sample
    title: Sample report — Nethrys
    description: A specimen of the free report. What we would keep, what
    we would throw away, and what the repair would change.

/en/repair
    title: Repair — Nethrys
    description: How a website vulnerability gets confirmed, closed, and
    checked. No public price. No guarantee of a site that cannot be broken.

/en/request
    title: Request a passive review — Nethrys
    description: Ask for a passive review of a website you own. No scan
    runs from this page.

404
    title: Not found — Nethrys
    H1: This page is not on the site.
    Link: Back to the start

Rodapé, linha:
    Nethrys closes what a stranger can already see on a website.

--------------------------------------------------------------------------------
6.9 PORTUGUÊS — HOME /pt
--------------------------------------------------------------------------------

Kicker:
    Vulnerabilidades em sites

H1:
    Nós fechamos o que um estranho já consegue ver.

Lead:
    A Nethrys olha a superfície pública de um site, escreve um relatório
    curto do que é real e conserta. A análise é gratuita. O trabalho é o
    conserto. Não fazemos um ataque para produzir o relatório gratuito.

Primário:
    Pedir a análise passiva

Secundário:
    Ver um relatório de amostra

Bloco, título:
    Quatro consequências. Não um catálogo de medo.

Itens:
    Dados de clientes deixados onde podem ser levados.
    Uma página de pagamento que pode ser alterada ou observada.
    O site fora do ar num dia em que precisava vender.
    O domínio mal visto pelo Google e pelos clientes.

Amostra, título:
    O que o relatório gratuito contém

Linhas:
    O que parece real, com o rastro público.
    O que jogamos fora como ruído.
    O que o conserto mudaria.

Corte:
    Um PDF cru de scanner não é relatório. Não enviamos um.

IA, título:
    O furo antigo deixou de esperar.

Corpo:
    A falha de um plugin velho ficava parada. Não fica como ficava. Em
    2026, pesquisas públicas do time de ameaças do Google e da OpenAI
    mostraram atacantes usando modelos para escrever e adaptar exploits
    contra falhas que já eram conhecidas. A invasão não é nova. A janela
    é mais curta. Relatório que ninguém conserta é o furo. Fechar é o
    trabalho.

Duas ofertas, título:
    Dois passos. Não confunda os dois.

Gratuito —
    Um olhar passivo sobre o que já é público. Um relatório curto.
    Sem exploit. Sem teste de login. Sem mudança no site.

Pago —
    Confirmamos o que é real e fechamos, ou ficamos ao lado de quem fecha.
    Você recebe o registro da mudança e da conferência. Escopo e preço
    voltam na resposta, porque os sites não são iguais.

Fecho, título:
    Se o site é seu, peça o olhar.

Linha:
    Se não é seu, não peça. Vamos recusar.

Ação:
    Pedir a análise passiva

--------------------------------------------------------------------------------
6.10 PORTUGUÊS — /pt/amostra
--------------------------------------------------------------------------------

Kicker: Amostra

H1: Um exemplar. Não um cliente.

Lead:
    Esta é a forma do relatório gratuito. Os nomes são inventados. O
    julgamento é o julgamento que fazemos de verdade: ficar com o que
    importa, cortar o ruído, dizer o que o conserto faria.

Título da tabela:
    Exemplar, não um cliente.

Linha 1
    Rastro público: Um caminho de admin ainda ligado a partir de uma página antiga.
    Por que importa: Está na frente dos pedidos.
    Julgamento: Real o bastante para fechar.
    Conserto: Tirar ou colocar uma trava de verdade. Conferir de fora.

Linha 2
    Rastro público: O nome de um componente e uma versão velha no código da página.
    Por que importa: Essa versão é do tipo que hoje é tentado em horas depois de um relato público.
    Julgamento: Real o bastante para fechar.
    Conserto: Atualizar e confirmar que a versão velha sumiu.

Linha 3
    Rastro público: Uma nota genérica de servidor de e-mail vinda de um scan de prateleira.
    Por que importa: Não toca o site, os pedidos nem os dados.
    Julgamento: Ruído. Não entraria no relatório.
    Conserto: Nenhum.

Linha 4
    Rastro público: Um script de pagamento carregado de um host que o site já não usa.
    Por que importa: Um cliente pode ser enviado para outro lugar.
    Julgamento: Real o bastante para fechar.
    Conserto: Remover o script. Fazer um pedido real como conferência.

Abaixo:
    O relatório gratuito para aqui. Não inclui um exploit que funciona,
    uma senha roubada, nem a promessa de que não existe mais nada.
    Se quiser fechado o que está marcado como real, isso é o conserto.

Ação: Pedir a análise passiva

--------------------------------------------------------------------------------
6.11 PORTUGUÊS — /pt/conserto
--------------------------------------------------------------------------------

Kicker: Conserto

H1: O relatório é a porta. O conserto é o trabalho.

Lead:
    Depois do relatório gratuito, se você quiser fechar o que é real, nós
    confirmamos cada item e então mudamos o site. Perguntamos antes de
    qualquer coisa que toque a produção. Ter olhado não foi permissão para
    editar.

01 Confirmar
    Reproduzimos o rastro público de fora. Se não reproduz, não se fecha,
    e não se cobra como se tivesse sido fechado.
02 Fechar
    Nós editamos, ou sentamos com quem edita. A mudança é a menor que
    elimina o caminho.
03 Conferir
    Alguém confere de fora da pessoa que editou. O registro diz o que
    mudou, como foi conferido e o que ficou de propósito.

Não está incluído:
    Garantia de que o site nunca possa ser quebrado.
    Uma lista longa de achados baixos para parecer ocupado.
    Uma mensalidade que é, na verdade, uma fila.
    Teste de contas, senhas ou dados de clientes.

Preço:
    Não há preço público. A resposta diz o limite e o custo desse limite.
    Um cardápio idêntico seria mentira.

IA, duas frases:
    Falhas conhecidas estão sendo tentadas mais rápido do que eram.
    O conserto é como você sai dessa janela.

Ação: Pedir a análise passiva

--------------------------------------------------------------------------------
6.12 PORTUGUÊS — /pt/pedido
--------------------------------------------------------------------------------

H1: Peça a análise passiva.

Linhas:
    Envie o site e o seu e-mail. Respondemos com o relatório curto, ou com um não.
    Marcar a caixa é a autorização. Sem isso, não há pedido.
    Esta página não varre nada. Uma pessoa lê o pedido.

Caixa:
    Sou dono deste site, ou estou autorizado pelo dono a pedir uma análise
    passiva do que já é público. Entendo que isto não é permissão para
    atacar, testar logins ou alterar o site.

Botão: Enviar o pedido

Nota: Nada é varrido quando você aperta o botão.

Fallback:
    Seu aplicativo de e-mail deve abrir com o pedido. Se não abrir, escreva
    para contact@nethrys.com com o endereço do site e a autorização.

titles:
    /pt  Nethrys
    description: A Nethrys encontra o que um estranho já consegue ver no
    seu site e fecha. A análise passiva é gratuita. O trabalho é o conserto.
    /pt/amostra  Relatório de amostra — Nethrys
    /pt/conserto  Conserto — Nethrys
    /pt/pedido  Pedir a análise passiva — Nethrys
    404 H1: Esta página não está no site.
    Link: Voltar ao início
    Rodapé: A Nethrys fecha o que um estranho já consegue ver num site.

--------------------------------------------------------------------------------
6.13 ESPANHOL — HOME /es
--------------------------------------------------------------------------------

Kicker:
    Vulnerabilidades en sitios web

H1:
    Cerramos lo que un extraño ya puede ver.

Lead:
    Nethrys mira la superficie pública de un sitio, escribe un informe
    corto de lo que es real y lo repara. La revisión es gratuita. El
    trabajo es la reparación. No hacemos un ataque para producir el
    informe gratuito.

Primario:
    Pedir la revisión pasiva

Secundário:
    Ver un informe de muestra

Título do bloco:
    Cuatro consecuencias. No un catálogo del miedo.

Itens:
    Datos de clientes dejados donde pueden llevárselos.
    Una página de pago que puede modificarse u observarse.
    El sitio caído un día en que necesitaba vender.
    El dominio mal visto por Google y por los clientes.

Amostra, título:
    Qué contiene el informe gratuito

Linhas:
    Lo que parece real, con el rastro público.
    Lo que tiramos por ser ruido.
    Lo que cambiaría la reparación.

Corte:
    Un PDF crudo de escáner no es un informe. No enviamos uno.

IA, título:
    El agujero viejo ya no espera.

Corpo:
    La falla de un plugin viejo se quedaba quieta. Ya no se queda como
    antes. En 2026, investigaciones públicas del equipo de amenazas de
    Google y de OpenAI mostraron atacantes usando modelos para escribir
    y adaptar exploits contra fallas que ya se conocían. La intrusión no
    es nueva. La ventana es más corta. Un informe que nadie repara es el
    agujero. Cerrarlo es el trabajo.

Duas ofertas, título:
    Dos pasos. No los confunda.

Gratuito —
    Una mirada pasiva a lo que ya es público. Un informe corto.
    Sin exploit. Sin prueba de acceso. Sin cambio en el sitio.

Pago —
    Confirmamos lo que es real y lo cerramos, o nos quedamos al lado de
    quien lo cierra. Usted recibe el registro del cambio y de la
    comprobación. El alcance y el precio vuelven en la respuesta, porque
    los sitios no son iguales.

Fecho:
    Título: Si el sitio es suyo, pida la mirada.
    Linha: Si no es suyo, no pida. Vamos a negar.
    Ação: Pedir la revisión pasiva

--------------------------------------------------------------------------------
6.14 ESPANHOL — /es/muestra
--------------------------------------------------------------------------------

Kicker: Muestra

H1: Un ejemplar. No un cliente.

Lead:
    Esta es la forma del informe gratuito. Los nombres son inventados.
    El juicio es el juicio que de verdad hacemos: quedarnos con lo que
    importa, cortar el ruido, decir qué haría la reparación.

Título da tabela:
    Ejemplar, no un cliente.

Linha 1
    Rastro público: Una ruta de administración todavía enlazada desde una página vieja.
    Por qué importa: Está delante de los pedidos.
    Juicio: Lo bastante real para cerrarlo.
    Reparación: Quitarla o poner un cerrojo de verdad. Comprobar desde fuera.

Linha 2
    Rastro público: El nombre de un componente y una versión vieja en el código de la página.
    Por qué importa: Esa versión es de las que hoy se intentan a las horas de un informe público.
    Juicio: Lo bastante real para cerrarlo.
    Reparación: Actualizar y confirmar que la versión vieja desapareció.

Linha 3
    Rastro público: Una nota genérica de servidor de correo salida de un escáner de estantería.
    Por qué importa: No toca el sitio, los pedidos ni los datos.
    Juicio: Ruido. No entraría en el informe.
    Reparación: Ninguna.

Linha 4
    Rastro público: Un script de pago cargado desde un host que el sitio ya no usa.
    Por qué importa: Un cliente puede ser enviado a otro lugar.
    Juicio: Lo bastante real para cerrarlo.
    Reparación: Quitar el script. Hacer un pedido real como comprobación.

Abaixo:
    El informe gratuito se detiene aquí. No incluye un exploit que funcione,
    una contraseña robada, ni la promesa de que no existe nada más.
    Si quiere cerrado lo marcado como real, eso es la reparación.

Ação: Pedir la revisión pasiva

--------------------------------------------------------------------------------
6.15 ESPANHOL — /es/reparacion
--------------------------------------------------------------------------------

Kicker: Reparación

H1: El informe es la puerta. La reparación es el trabajo.

Lead:
    Después del informe gratuito, si quiere cerrar lo que es real,
    confirmamos cada punto y entonces cambiamos el sitio. Preguntamos
    antes de cualquier cosa que toque producción. Haber mirado no fue
    permiso para editar.

01 Confirmar
    Reproducimos el rastro público desde fuera. Si no se reproduce, no se
    cierra, y no se cobra como si se hubiera cerrado.
02 Cerrar
    Editamos nosotros, o nos sentamos con quien edita. El cambio es el
    menor que elimina el camino.
03 Comprobar
    Alguien comprueba desde fuera de la persona que editó. El registro
    dice qué cambió, cómo se comprobó y qué se dejó a propósito.

Não está incluído:
    Una garantía de que el sitio no pueda romperse nunca.
    Una lista larga de hallazgos bajos para parecer ocupados.
    Una mensualidad que en realidad es una cola.
    Una prueba de cuentas, contraseñas o datos de clientes.

Preço:
    No hay precio público. La respuesta dice el límite y el costo de ese
    límite. Un menú idéntico sería una mentira.

IA:
    Las fallas conocidas se están intentando más rápido que antes.
    La reparación es como se sale de esa ventana.

Ação: Pedir la revisión pasiva

--------------------------------------------------------------------------------
6.16 ESPANHOL — /es/pedido
--------------------------------------------------------------------------------

H1: Pida la revisión pasiva.

Linhas:
    Envíe el sitio y su correo. Respondemos con el informe corto, o con un no.
    Marcar la casilla es la autorización. Sin eso, no hay solicitud.
    Esta página no escanea nada. Una persona lee la solicitud.

Caixa:
    Soy dueño de este sitio, o estoy autorizado por el dueño para pedir
    una revisión pasiva de lo que ya es público. Entiendo que esto no es
    permiso para atacar, probar accesos o cambiar el sitio.

Botão: Enviar la solicitud

Nota: No se escanea nada al pulsar el botón.

Fallback:
    Su aplicación de correo debe abrirse con la solicitud. Si no se abre,
    escriba a contact@nethrys.com con la dirección del sitio y la autorización.

titles:
    /es Nethrys
    description: Nethrys encuentra lo que un extraño ya puede ver en su
    sitio y lo cierra. La revisión pasiva es gratuita. El trabajo es la reparación.
    /es/muestra Informe de muestra — Nethrys
    /es/reparacion Reparación — Nethrys
    /es/pedido Pedir la revisión pasiva — Nethrys
    404 H1: Esta página no está en el sitio.
    Link: Volver al inicio
    Rodapé: Nethrys cierra lo que un extraño ya puede ver en un sitio web.

================================================================================
7. SISTEMA VISUAL
================================================================================

7.1 Princípio
    Um sistema só. Tokens no CSS. Sem hex solto no componente. Sem segundo
    tema. Sem modo escuro alternativo. O site já é desenhado.
    Referência de temperamento: escritório, não conferência de hacker e não
    clone cinza de página da Apple com botão azul #0071E3. Essa versão
    antiga está morta.

7.2 Cores
    --color-ink: #141210
    --color-paper: #f4f0e8
    --color-paper-2: #e7e1d6
    --color-void: #0c0b09
    --color-void-2: #171512
    --color-line: #2c2824
    --color-line-paper: #d8d0c4
    --color-cream: #f7f3ec
    --color-mute: #7d776c
    --color-mute-dark: #a39c90
    --color-brass: #b8925a
    --color-ok: #7d9a72
    --color-risk: #c45c3e
    Papel com tinta ink. Void com cream. Nunca o inverso.
    Se mute-dark sobre void ou mute sobre paper falhar contraste AA de
    corpo (4.5:1), criar --color-body-dark #c8c2b8 e --color-body-paper
    #4a453c para parágrafo. Meta pode continuar mais quieta se for grande
    o bastante. Não “deixar quase”.
    Latão só em kicker, número de passo e na palavra specimen/exemplar.
    Nunca em botão, nunca em parágrafo, nunca em faixa larga.
    risk só na palavra de julgamento “real o bastante” se couber, e o
    texto diz a mesma coisa. ok só em “ruído”. Sem banner vermelho.

7.3 Tipo
    Newsreader nos títulos e no wordmark. Inter no resto.
    Pesos 400, 500, 600. Sem 300. Sem itálico decorativo. Sem terceira fonte.
    Fallback: Georgia e system-ui.
    Hero: serifada, text-5xl no telefone e text-6xl no desktop, no máximo
    três linhas em 390 px. Se não couber, reduz até caber. Não diminuir o
    sentido da frase.
    Corpo de introdução text-lg com max-w-xl. Não atravessar a janela.

7.4 Espaço e coluna
    max-w-6xl, px-5. Foto de faixa, se houver, é a única coisa na borda da
    janela. Seção com py-20 desktop e py-16 se no telefone sobrar buraco.
    Não usar min-h-screen em toda seção. Hero não é obrigado a 100 vh.
    Um botão primário por viewport. O meio da home usa link de texto.

7.5 Nav
    h-16, fundo void, borda de 1 px line, sticky.
    Botão pill, min-h-11, fundo cream e texto ink no escuro. No papel, o
    primário inverte: fundo ink, texto cream.
    Seletor EN PT ES em texto pequeno, o atual em cream e os outros em
    mute-dark. Área de toque de cada um pelo menos 44 px de altura, mesmo
    que a letra seja pequena: padding, não fonte gigante.
    Item da página atual no menu distinguível por peso ou cor, sem pintar
    uma pílula que brigue com o botão.

7.6 Fotos
    No máximo duas no site inteiro, e nenhuma é obrigatória se a amostra
    em HTML já explicar o trabalho.
    Se entrar foto: mesa escura com papel e sem texto legível na tela; ou
    detalhe de metal e papel. Na página do conserto, não na frente do
    formulário.
    Proibido: capuz, escudo, cadeado gigante, castelo, circuito, matriz,
    robô, mapa com arcos, dashboard com a palavra THREAT, pessoa de headset,
    aperto de mão, bandeira.
    Alt na língua da página. Legenda fora da imagem. img de verdade, arquivo
    em /images, não hotlink.

7.7 Movimento
    Hover de cor em 150–200 ms. Sem pular, sem glow, sem texto que se digita,
    sem contador, sem parallax, sem preloader com frase de ficção.
    Prefers-reduced-motion: sem scroll suave e sem transform.
    O texto do hero está no HTML do primeiro frame.

7.8 Amostra visual
    A tabela do specimen é HTML, texto selecionável, não um jpg de relatório.
    No mobile vira bloco empilhado. Sem scroll horizontal.

7.9 Formulário
    Campos com label visível, não só placeholder.
    Erro em texto, não só em cor: URL vazia, e-mail sem forma mínima, caixa
    desmarcada. Mensagens nas três línguas.
    URL: aceitar com ou sem https, recusar vazio e recusar texto sem ponto.
    Não prometer validar se o domínio existe.
    Caixa não vem marcada.
    Foco visível, anel 2 px brass com offset, em link, botão e campo.
    Nunca outline: none sem substituto.

================================================================================
8. AMOSTRA — REGRAS DE HONESTIDADE
================================================================================

8.1 A palavra specimen / exemplar / ejemplar aparece no h1 e de novo na tabela.
8.2 Nenhum domínio real de terceiro. Nenhum banco, nenhuma loja famosa,
    nenhum nome de pessoa.
8.3 A linha de ruído é obrigatória. Sem ela a amostra vira marketing de medo.
8.4 Não há bloco de código de exploit, request copiável, senha ou payload.
8.5 Não há print falso de Acunetix, Burp ou qualquer console de ferramenta.

================================================================================
9. FORMULÁRIO, AUTORIZAÇÃO, LIMITES
================================================================================

9.1 O site não ataca, não autentica em sistema alheio, não executa scanner,
    não chama API de vulnerabilidade, não guarda resultado de varredura.
9.2 A caixa desmarcada é condição do botão. Botão inerte sem ela, com o
    motivo escrito, não só disabled mudo.
9.3 Não há segundo checkbox de marketing.
9.4 E-mail único em todo o site: contact@nethrys.com.
9.5 Se o pedido usar mailto, o corpo leva URL, e-mail, o texto da
    autorização e o campo opcional. Assunto conforme a seção 4.5 na língua
    da página.
9.6 Não coletar dado além desses. Sem pixel, sem tag manager, sem chat,
    sem cookie banner de mentira. Se não há cookie de rastreamento nosso,
    não há banner.
9.7 Não há conta, não há login, não há “entrar com Grok” desenhado por nós.
9.8 Menção a polícia, federal, perícia, governo: zero.
9.9 Palavras de pânico no site: hacked, hackeado, invadido, breached,
    compromised, urgent, últimas vagas. Zero.

================================================================================
10. ACESSO, PERFORMANCE, SEO
================================================================================

10.1 Um h1 por página. Menu não é h1.
10.2 Tab na ordem visual. Sem div clicável.
10.3 Zoom e 390 px sem overflow horizontal.
10.4 theme-color #0c0b09.
10.5 title e description da seção 6 em cada rota.
10.6 hreflang en, pt, es e x-default para o inglês.
10.7 Canonical de cada rota para ela mesma.
10.8 Não bloquear / no robots.
10.9 Cartão de compartilhamento: void, wordmark creme, um fio latão, a
     frase do h1 inglês “We close what a stranger can already see.” Sem
     robô e sem escudo. Sem a palavra elite.
10.10 Favicon: N em creme sobre void, SVG, legível a 16 px.
10.11 Sem biblioteca de animação, sem three, sem carrossel.
10.12 Build de produção tem de servir o mesmo texto. Dev sozinho não basta.
10.13 Selo da plataforma, se existir, não pode cobrir o botão nem o seletor.
      Ajuste de respiro, não esconder o selo.

================================================================================
11. RUBRICA — FALHOU SE QUALQUER ITEM ABAIXO FALHAR
================================================================================

Cada item: ou está como está escrito, ou se corrige antes de dizer pronto.
Não se pede ao dono para perceber.

11.01 H1 inglês é “We close what a stranger can already see.”
11.02 H1 português é “Nós fechamos o que um estranho já consegue ver.”
11.03 H1 espanhol é “Cerramos lo que un extraño ya puede ver.”
11.04 Nenhuma home usa “The report is not the work” como h1.
11.05 O gratuito e o pago estão separados na home, com os limites do gratuito.
11.06 A amostra tem a linha de ruído que não entra no relatório.
11.07 A amostra diz que não é um cliente.
11.08 A página de conserto diz que olhar não é permissão para editar.
11.09 A página de conserto não promete site impossível de quebrar.
11.10 Não há preço numérico.
11.11 Não há “a partir de”.
11.12 Não há logo de ferramenta, palavra Acunetix, Burp, Nessus, Qualys, Nmap.
11.13 Não há a palavra parceiro/partner/socio aplicada a software.
11.14 Não há Fortune, %, trusted by, depoimento, foto de equipe.
11.15 Não há bandeira no seletor.
11.16 Não há leitura de IP para idioma. Busca no código por geoip, ipapi,
      country_code usada para língua: zero.
11.17 A URL /pt/amostra permanece em português mesmo se o navegador estiver
      em inglês.
11.18 Trocar EN/PT/ES guarda a escolha e a próxima visita à raiz obedece.
11.19 As três línguas têm as quatro rotas. Nenhuma é um resumo da outra.
11.20 html lang bate com a rota.
11.21 A seção de IA não é o hero e não cita porcentagem.
11.22 A seção de IA não diz que a Nethrys usa IA para proteger.
11.23 A seção de IA não tem imagem de robô.
11.24 Não há contador, timer, pop-up, chat.
11.25 Não há as palavras hacked, invadido, hackeado, urgent, vagas.
11.26 Não há menção a polícia, perícia, federal, governo.
11.27 O formulário tem URL, e-mail, caixa desmarcada, campo opcional. Só.
11.28 Sem a caixa, o pedido não sai, e o motivo está escrito.
11.29 A página de pedido diz que o botão não varre nada.
11.30 Não há barra de progresso de scan.
11.31 Não há exploit, payload ou request de ataque copiável.
11.32 E-mail único contact@nethrys.com.
11.33 Assunto do mailto na língua da página, como na seção 4.5.
11.34 404 na língua coerente, com volta para a home dessa língua.
11.35 Wordmark volta à home da língua atual, não sempre ao inglês.
11.36 Um h1 por página.
11.37 Contraste de parágrafo medido. Token ajustado se falhar AA.
11.38 Latão não é cor de botão nem de parágrafo.
11.39 Fundo não é #F5F5F7 e botão não é #0071E3.
11.40 Sem hex solto de roxo, ciano, neon.
11.41 Newsreader no wordmark e nos h1. Inter no formulário.
11.42 Sem terceira fonte.
11.43 Mobile 390: h1 em no máximo três linhas, sem overflow horizontal,
      seletor tocável, formulário usável.
11.44 Desktop: coluna max-w-6xl, parágrafo não atravessa a janela.
11.45 Tabela da amostra empilha no mobile.
11.46 Foco visível no seletor, nos links, nos campos e no botão.
11.47 Reduced motion respeitado.
11.48 Hero legível sem esperar animação.
11.49 title e description distintos por rota, nas três línguas.
11.50 hreflang presente.
11.51 Imagem, se existir, não tem texto THREAT e não é ilustração de ataque.
11.52 Se não houver foto boa, o site fica sem foto. Não se substitui por
      círculo, triângulo e linha.
11.53 Favicon N legível.
11.54 Cartão de compartilhamento com a frase inglesa do h1, sem escudo.
11.55 Sem analytics nosso, sem newsletter, sem blog vazio, sem login.
11.56 Console do navegador sem erro nas doze rotas.
11.57 Build de produção serve o h1 inglês em /en.
11.58 Selo da plataforma não cobre o seletor nem o botão.
11.59 Texto selecionável. H1 não é imagem.
11.60 A linha de ruído existe nas três línguas.
11.61 “Dois passos / Two steps / Dos pasos” existe na home.
11.62 O fecho recusa quem não é dono, nas três línguas.
11.63 Kicker é a categoria (website vulnerabilities e equivalentes), não o
      nome em caixa alta.
11.64 Sem ponto de exclamação no site.
11.65 Sem emoji.
11.66 Sem Lorem, TODO, coming soon, em breve.
11.67 Sem “elite”, “premium”, “world-class” no texto visível.
11.68 Cursor de clique em botão e link.
11.69 Labels visíveis no formulário, nas três línguas.
11.70 Erros de formulário nas três línguas, em texto.
11.71 Raiz / não fica numa página vazia: redireciona.
11.72 Trocar de língua no meio de /en/sample leva a /pt/amostra ou
      /es/muestra, não à home.
11.73 O mesmo para repair e request.
11.74 Não há página /partners, /tools, /blog, /team, /pricing.
11.75 O specimen não cita empresa real.
11.76 O passo Confirm diz que o que não reproduz não é cobrado como fechado.
11.77 Há um único verbo principal: pedir a análise. O conserto não tem
      um segundo produto com outro botão de compra.
11.78 O construtor olhou screenshot desktop e mobile da home inglesa,
      da amostra, do formulário, e de uma home em português.
11.79 O construtor não perguntou qual headline o dono prefere.
11.80 O primeiro viewport não depende de vídeo, de IA ilustrada, nem de logo.

================================================================================
12. SEQUÊNCIA E TESTE
================================================================================

12.1 Ordem
    1. Tokens, tipo, foco, base.
    2. Nav com seletor e rodapé.
    3. As doze rotas com o texto deste arquivo.
    4. Redirecionamento da raiz.
    5. Memória da escolha de língua.
    6. Formulário com validação e mailto ou equivalente honesto.
    7. 404.
    8. Contraste.
    9. Checagem de navegador nas rotas, desktop e mobile.
    10. Rubrica da seção 11. Corrigir falha antes de falar com o dono.
    11. Build de produção e uma checagem de que /en contém o h1.

12.2 Teste, em silêncio
    - Abrir /en. Ler o h1. Ver os dois passos. Ver a seção de IA abaixo,
      não acima. Abrir a amostra. Achar a linha de ruído. Abrir o conserto.
      Achar “looking was not permission”. Abrir o pedido. Tentar enviar sem
      a caixa e ver a recusa. Marcar, ver que o texto diz que nada é varrido.
    - Trocar para PT no meio da amostra e cair em /pt/amostra com o mesmo
      exemplar traduzido.
    - Trocar para ES na home e ler o h1 espanhol.
    - Abrir /pt direto com a barra, sem passar pelo inglês, e continuar em
      português.
    - Abrir uma rota inválida.
    - Repetir /en a 390 px.
    - Tab até o botão.
    - Buscar no código: Acunetix, Fortune, hacked, invadido, ipapi, elite.
      Zero no texto visível. Zero de IP para língua.

12.3 Fracasso
    Se a prévia parecer o site antigo de três colunas abstratas, falhou.
    Se parecer um scanner pedindo demo, falhou.
    Se a língua mudar sozinha por país, falhou.
    Se o dono não entender em dez segundos que o grátis é um olhar e o
    pago é fechar, falhou.

12.4 O que dizer ao dono no fim
    Onde está a prévia. A frase do topo. Que há inglês, português e espanhol
    no seletor, não por IP. Que o pedido não dispara varredura. Que não há
    logos de ferramenta. Sem pedir escolha de cor. Sem nota inflada.

12.5 Fora desta versão, não fingir
    Case real, quando existir um que possa ser anonimizado de verdade.
    Preço público, se um dia os trabalhos forem iguais, o que não são.
    Mais línguas, só quando houver e-mail sendo escrito nelas.
    Domínio próprio, quando o dono disser que o visual fechou.

================================================================================
FIM
================================================================================

O construtor que receber este texto não pesquisa de novo e não pergunta.
Constrói até a seção 12.2 passar.
O produto é o conserto do site. A porta é a análise passiva autorizada.
A IA explica a pressa e não a marca. O IP não escolhe a língua.
