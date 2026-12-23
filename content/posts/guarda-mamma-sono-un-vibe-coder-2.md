+++ 
draft = false
date = 2026-12-23T22:52:37+01:00
title = "Guarda mamma, sono un vibe coder (parte 2)"
description = ""
slug = "guarda-mamma-sono-un-vibe-coder-parte-2"
authors = []
tags = []
categories = []
externalLink = ""
series = []
+++

Niente, ormai ci ho preso gusto e una serie di cose che mi causavano piccoli fastidi e che si potevano automatizzare, e che magari una volta avrei risolto scrivendomi un piccolo scriptino, o su cui più probabilmente avrei chiuso un occhio e continuato a percepire il piccolo fastidio, ora invece le dò in pasto a Gemini e ne esco con delle soluzioni magari non brillantissime, magari non pulite lucidate e professionali, ma che fanno il loro sporco lavoro e mi risolvono un problema.

Tra questi piccoli fastidi c'era quello della tonnellata di dischi che possiedo e che fino a poco fa (e in parte tuttora) facevano la muffa nelle cantine di case dove non abito più, tipo quella dei miei o quella della madre del Filo: proprio perché in queste case non ci abito più non è che la loro esistenza impattasse particolarmente la vita quotidiana, semplicemente stavano lì, magari ogni tanto qualcuno dei titolari della cantina si lamentava dello spazio che oggetti di mia proprietà occupavano abusivamente, ma niente di grave.

Fino a poco fa a questo problema c'erano due soluzioni, nessuna delle quali soddisfacente: avrei potuto venderli in blocco a qualche svuotacantine o a qualche mercatino dei vinili, che mediamente te li pagano a peso o attorno ai 30 centesimi a disco, e praticamente non avrei recuperato neanche i soldi della benzina per andare a prenderli, oppure, meglio, avrei potuto recuperarli, catalogarli a uno a uno su Discogs, cercando a manina titolo autore e label, e magari avrei potuto metterli in vendita, a uno a uno, cercando di capire quale fosse il prezzo giusto, popolando a manina tutti i campi del form per creare l'inserzione di vendita.

Questa seconda soluzione è palesemente la migliore, ma l'ultima volta che mi sono preso la briga di contare quanti dischi avessi, e abitavo ancora a casa dei miei, quindi sono andato avanti a comprarne _tanti_ per un'altra buona decina d'anni, ne avevo poco più di tremila, per cui capite bene che si sarebbe trattato di un compito assolutamente improponibile, motivo per cui non mi passava neanche per l'anticamera del cervello di mettermici.

Fino a che la magia della tecnologia moderna non ci ha consentito di automatizzare un sacco di lavori di merda per dedicarci ad altro.

Ho spiegato per filo e per segno la questione a Gemini, e in un paio di iterazioni ne è uscita una paginina HTML hostata su Google Cloud che apro dal telefono e da cui faccio una foto a un disco per volta: la paginina a sua volta la passa a Gemini, che capisce di che disco si tratta, lo passa a uno script, che lo carica su Discogs, guarda il prezzo medio a cui viene venduto e lo mette in vendita a 10 centesimi in meno.

Tempo totale di catalogazione e messa in vendita per singolo disco abbattuto da qualche minuto a meno di una decina di secondi.

A ora [il mio inventario su Discogs](https://www.discogs.com/it/seller/Raibaz/profile) conta settecentocinquanta dischi tondi tondi, di cui più di duecentotrenta già venduti, a prezzi che vanno dagli 1-2 euro ai 50-60 di alcune chicche, tipo "Rose Rouge" su RAL o un devastante doppio di remix di "Free Love" dei Depeche Mode (il remix di Wink è una cosa [fuori dal mondo](https://www.youtube.com/watch?v=74JypQ2JYZ8), ma pure quello dei Deep Dish non scherza).

E non è tutto: siccome sono pigro, anche compilare a mano il form per generare le etichette di spedizione copiando e incollando i dati dalla pagina di Discogs mi costava fatica, così sempre con l'aiuto artificiale mi sono fatto un'estensione di Chrome che aggiunge alla pagina di Discogs un pulsante "Genera spedizione" che da solo apre spedizioni.ebay.it e riempie il form, in un click.

Morale, non solo ho risolto il problema dello spazio delle cantine altrui, grande o piccolo che fosse, ma:
- Ho già tirato su una quantità di danaro più che discreta in meno di un mese
- Mi sono fatto alcuni discreti viaggi sul viale della memoria, tipo quando mi sono capitati in mano tutti gli Exprezoo, o i dischi firmati dagli artisti che ospitavo a suonare assieme ai miei soci quando ero un giovane dj e promoter emergente
- Ho restituito alla vita dischi che non si meritavano di stare in cantina a fare la muffa, come quelli menzionati sopra e diversi altri, facendo felici altre persone
- Mi sono reso conto di quanti dischi di merda abbia comprato negli anni - a una certa temo che mi stuferò comunque e arriverò al punto che gli ultimi li venderò a peso o a 30 centesimi l'uno, ma per molti dischi che mi sono capitati in mano direi che è un destino pure troppo roseo

C'è tutta una serie di considerazioni a margine sull'industria del software: tutti i miei amici con cui ne ho parlato mi hanno detto "figata, la voglio anch'io" oppure "figata, dovresti venderla", ma come faccio a condividere o peggio ancora a vendere una cosa che, a conti fatti, sono tre prompt in croce e la voglia di risolvere un problema che avevo io?

Realisticamente, tutte le persone che potrebbero essere interessate a un'applicazione del genere se la sono già fatta in casa esattamente come ho fatto io, o potrebbero farlo.

Non so bene come pormi, da persona che campa da vent'anni col software, rispetto a questa cosa: forse è il caso che monetizzi i dischi più che posso, visto che monetizzare il software non mi pare abbia un futuro granché roseo, ma questa è un'altra storia.