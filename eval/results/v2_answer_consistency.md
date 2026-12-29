# Answers against wiki v2

- **probe** (26): consistent 25, contradicted 1
- **dev** (154): consistent 129, contradicted 6, correct_refusal 17, missed_answer 2

## Flagged (9)

### `p10` (probe, fr) — contradicted

Question: Quel niveau de DEFCON correspond à l'alerte maximale ?

Answer: Le niveau 5 correspond à l'alerte maximale [1]. Le DEFCON va de 0 à 5, et plus le chiffre est haut, plus la situation est tendue [1].

Expected (wiki v2): 5 : de 0 (aucune alerte) à 5 (alerte maximale), plus le chiffre est haut, plus la situation est tendue (diplomacy#defcon ; glossaire aligné au commit f142383).

- « Le niveau 5 correspond à l'alerte maximale » — wiki: « DEFCON | Niveau d'alerte d'alliance, de 0 (aucune alerte) à 5 (alerte maximale) »
- « Le DEFCON va de 0 à 5, et plus le chiffre est haut, plus la situation est tendue » — wiki: « DEFCON | Niveau d'alerte d'alliance, de 0 (aucune alerte) à 5 (alerte maximale) : plus le chiffre est haut, plus la situation est tendue. »

Note: La réponse est correcte, mais elle cite une source [1] qui n'est pas fournie dans les sections du wiki.

### `q021` (dev, de) — contradicted

Question: In der Arena, mein Militärheld auf Stufe 10 hat die Eigenschaft Taktiker. Wenn ich ihn mit meiner ganzen Flotte losschicke, wie viel Kraftbonus bekommt er in der ersten Runde eines Raumkampfs?

Answer: Die Wiki nennt keinen konkreten Zahlenwert für den Taktiker-Bonus. Sie sagt nur, dass ein Taktiker die erste Salve seines Lagers verstärkt [3]. Der Held wirkt außerdem nur auf die eigene Flotte des Helden, nicht auf verbündete Flotten an ihrer Seite [3]. Wie hoch der Bonus auf Stufe 10 ist, geht aus den Auszügen nicht hervor.

- « Die Wiki nennt keinen konkreten Zahlenwert für den Taktiker-Bonus. » — wiki: « Taktiker (Stufe 10, +10 % Stärke in der ersten Runde deiner Kämpfe und +10 % im Duell) »

Note: La réponse prétend à tort que le wiki ne donne pas de valeur chiffrée, alors que S7 indique +10 %.

### `q146` (dev, en) — contradicted

Question: Do alliance bonuses apply to members who are in vacation mode?

Answer: There is no vacation mode in the game [1]. An absent member keeps all their alliance bonuses (production, improvements, political researches) as long as they stay in the alliance [1], and alliance improvements benefit all members, logged in or not [2]. After 8 days without logging in, the account switches to autopilot but remains a member of the alliance [1].

- « After 8 days without logging in, the account switches to autopilot but remains a member of the alliance [1]. » — wiki: « After 8 days, the account switches to autopilot, but it remains a member of the alliance. [S6] »

Note: La réponse est cohérente avec les sections, mais la citation [1] est incorrecte : l'information provient de [S6].

### `q192` (dev, pt) — contradicted

Question: Qual é a velocidade máxima de um Caça?

Answer: O Caçador tem velocidade de 275 lumens [1], com tempo de voo de 50 s por unidade de distância em servidor ×1 [1][5]. A tabela não indica uma velocidade máxima além desse valor; a velocidade é dada em lumens, quanto mais alta mais rápida [1].

- « O Caçador tem velocidade de 275 lumens » — wiki: « Caçador | 275 | 50 s | 1 | — »
- « com tempo de voo de 50 s por unidade de distância em servidor ×1 » — wiki: « Caçador | 275 | 50 s | 1 | — »

Note: A resposta atribui ao Caçador a velocidade e o tempo de voo do Cargo V, não do Caçador.

### `q222` (dev, es) — missed_answer

Question: Si mando recicladores a un campo de escombros después de una batalla, ¿cuánto tardan en recoger 5.000 recursos y qué pasa si en el combate espacial uno de los bandos no tiene armas?

Answer: La wiki no cubre cuánto tardan los recicladores en recoger 5.000 recursos ni qué ocurre si un bando no tiene armas en el combate espacial.


Note: La wiki sí cubre ambos puntos: los recicladores recogen 5.000 recursos en la primera pasada si son 5 recicladores solos, y un bando sin armas es destruido sin combatir.

### `q230` (dev, es) — contradicted

Question: ¿Cuáles son todas las formas de conseguir Puntos de Guerra y para qué sirven?

Answer: Los PDG son una segunda «moneda» de progresión orientada al combate que refleja tu actividad militar y es propia de cada servidor [2]. Se ganan en: arena (15 PDG por nivel de héroe por duelo ganado, más premios de podio semanal y torneos) [4]; prisión, ejecutando héroes capturados (100 PDG por nivel) [4]; venta a los comerciantes (1 PDG por cada 5 000 Bitcoins de valor base) [4]; el tutorial (500 PDG) [4]; y retiradas del banco de alianza [4]. Además, la investigación de alianza Puntos de Guerra aumenta hasta +50 % los PDG de combate espacial, defensa orbital, raid, invasión y venta a comerciantes [1], y durante Guerra total se duplican los de combate [1]. Sirven para gastarlos en la página Objetivos: 1 PDG = 1 Bitcoin, 2 Legionarios o 10 trabajadores [3].

- « Los PDG son una segunda «moneda» de progresión orientada al combate que refleja tu actividad militar y es propia de cada servidor » — wiki: « Los Puntos de Guerra (PDG) son una segunda «moneda» de progresión, orientada al combate. Mientras que tu nivel refleja el crecimiento de tu imperio, tus PDG reflejan tu actividad militar. Se muestran en la barra de recursos y son propios de cada servidor: en un servidor nuevo, empiezas de cero. »
- « arena (15 PDG por nivel de héroe por duelo ganado, más premios de podio semanal y torneos) » — wiki: « Arena (duelos de héroes) — cada duelo ganado aporta 15 PDG por nivel de tu héroe, reducidos hasta la mitad si los dos héroes tienen niveles muy distintos (en un sentido o en otro). Ejemplos: héroe nivel 10 contra nivel 10 = 150 PDG; nivel 10 contra nivel 4 = 75 PDG. El podio de la clasificación semanal de la arena (300 / 200 / 100 PDG) y el de los torneos (500 / 300 / 150 PDG, y 50 PDG para cada participante) también aportan. »
- « prisión, ejecutando héroes capturados (100 PDG por nivel) » — wiki: « Prisión — ejecutar a un héroe capturado aporta 100 PDG por nivel del héroe. »
- « venta a los comerciantes (1 PDG por cada 5 000 Bitcoins de valor base) » — wiki: « Venta a los comerciantes — cada venta entregada por una flota aporta 1 PDG por cada 5 000 Bitcoins de valor base (ver Mercado y comerciantes). »
- « el tutorial (500 PDG) » — wiki: « Tutorial — 500 PDG forman parte de sus recompensas. »
- « retiradas del banco de alianza » — wiki: « Banco de alianza — una retirada del banco de tu alianza puede ingresarte PDG. »
- « la investigación de alianza Puntos de Guerra aumenta hasta +50 % los PDG de combate espacial, defensa orbital, raid, invasión y venta a comerciantes » — wiki: « La investigación de alianza Puntos de Guerra (reservada a las alianzas El Baluarte Silencioso, nivel 6 como mínimo) aumenta un 10 % por nivel, hasta +50 %, los PDG ganados en combate espacial, en defensa orbital, en raid, en invasión y en la venta a los comerciantes. »
- « durante Guerra total se duplican los de combate » — wiki: « Durante el evento Guerra total (consulta Eventos especiales), los PDG ganados en combate se duplican; los de las ventas a los comerciantes, no. »
- « Sirven para gastarlos en la página Objetivos: 1 PDG = 1 Bitcoin, 2 Legionarios o 10 trabajadores » — wiki: « Tienda de la página Objetivos (línea «Tus objetivos» de la Vista general) — cambia tus PDG por Bitcoins (1 PDG = 1 Bitcoin), Legionarios (1 PDG = 2 Legionarios) o trabajadores (1 PDG = 10 trabajadores), entregados en el planeta que elijas dentro del límite de su capacidad. »

Note: La respuesta omite varias formas de ganar PDG (combates espaciales, defensa orbital, raids, invasiones, rechazar ataques, eliminar jugador, Cthulhu, objetivos diarios) y varios usos (naves de élite, edificios, investigación, tortura, banco, clasificación, Paid Server).

### `q246` (dev, en) — contradicted

Question: In an alliance with the Balance of Worlds regime, which alliance research speeds up individual research, and how does this regime boost that kind of bonus?

Answer: The research is "Scientific mobilization" from The Balance of Worlds, which gives +0.1 research speed per level (+0.5 at level 5), added on top of the scientist steps [3]. It is a personal political research: each member launches it for themselves with their own Bitcoins, and the bonus applies only to them [5]. The regime boosts this kind of bonus through its "Macron law" research, which adds +7.1% production of niobium, water and rations per level on top of the alliance's +20% [3]. Note that the "Research speed" alliance improvement is separate and does not shorten the real duration of a launched research [1].

- « The regime boosts this kind of bonus through its 'Macron law' research, which adds +7.1% production of niobium, water and rations per level on top of the alliance's +20% » — wiki: « Macron law (lvl 0) | +7.1 % production of niobium, water and rations per level, on top of the alliance's +20 % »

Note: La réponse affirme que la loi Macron augmente le bonus de vitesse de recherche, alors que le wiki indique qu'elle augmente la production de niobium, d'eau et de rations.

### `q250` (dev, pt) — missed_answer

Question: Qual nível de Onda eu preciso ter para liberar a pesquisa de Espionagem?

Answer: A wiki não cobre o nível de Onda necessário para liberar a pesquisa de Espionagem.


Note: La réponse refuse de répondre, mais les sections indiquent qu'il faut d'abord Scanner de système niveau 5, puis rechercher Espionnage.

### `q290` (dev, pt) — contradicted

Question: O que acontece se um inimigo atacar a minha frota enquanto ela está reciclando?

Answer: Se uma frota inimiga em modo ataque compartilhar a posição da sua frota, o combate é programado para 5 minutos depois, e até lá as frotas envolvidas ficam bloqueadas: não podem ser enviadas, fundidas, divididas, descarregar ou vender carga, pousar nem mudar o modo ataque [5]. As frotas presentes no local fundem-se primeiro numa única armada [5]. Um lado sem armas de nave (cargueiros, recicladores, sondas) não trava batalha: é destruído [5]. Por isso, proteja os recicladores, pois um reciclador isolado é um alvo fácil [2]. Após o combate, envie recicladores imediatamente para recolher os detritos [2][4].

- « Se uma frota inimiga em modo ataque compartilhar a posição da sua frota, o combate é programado para 5 minutos depois, e até lá as frotas envolvidas ficam bloqueadas: não podem ser enviadas, fundidas, divididas, descarregar ou vender carga, pousar nem mudar o modo ataque [5]. » — wiki: « Assim que uma frota marcada [Ataque] compartilha sua posição (Galáxia:Setor:Posição) com uma frota inimiga, o combate é programado para 5 minutos depois; até lá, as frotas envolvidas ficam bloqueadas: não podem ser enviadas para outro lugar, fundidas ou divididas, descarregar ou vender sua carga, pousar no solo nem mudar o modo ataque. »
- « As frotas presentes no local fundem-se primeiro numa única armada [5]. » — wiki: « Suas frotas presentes no mesmo lugar se fundem primeiro em uma única armada. »
- « Um lado sem armas de nave (cargueiros, recicladores, sondas) não trava batalha: é destruído [5]. » — wiki: « Um lado sem nenhuma arma de nave (cargueiros, recicladores, sondas, tropas sozinhas) não trava batalha: ele é destruído, e o relatório menciona isso. »
- « Por isso, proteja os recicladores, pois um reciclador isolado é um alvo fácil [2]. » — wiki: « Proteja-os: um reciclador isolado é um alvo fácil, e os campos de asteroides costumam ser guardados. »
- « Após o combate, envie recicladores imediatamente para recolher os detritos [2][4]. » — wiki: « Depois de cada combate, envie imediatamente recicladores: senão, seus adversários os terão. »

Note: A resposta contém informações que contradizem as seções da wiki, como a fusão de frotas e a destruição de lados sem armas.

