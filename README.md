# LightEleven
Una build di windows che punta a rendere Windows 11 più leggero e accessibile

## $${\color{#ff0000}Attenzione!}$$
Questa è una build di presentazione basata su Windows 11 21h2 con alcune migliorie da svolgere. La versione futura *dovrebbe* contenere migliorie e dovrebbe essere basata su Windows 11 24h2 / 25h2 (in base alla versione più recente).

## Installazione
1. Scaricare la iso del sistema operativo dalla pagina della release.
2. Utilizzare Rufus (Windows) o WoeUSB-ng (Linux) per flashare la iso su un supporto di archiviazione di massa.
3. Inserire il supporto nel PC di destinazione e accenderlo. Se il PC è lo stesso da cui è stato eseguito il flash, riavviare semplicemente il PC.
4. Avviare il menù di avvio del PC (HP = ESC, poi F9). Se non si dispone di ciò, avviare il BIOS (HP = ESC, poi F10; ASRock = Canc o F2; La maggior parte dei PC = ESC) e selezionare la scheda delle opzioni di avvio, poi sostituire Il disco del PC e il supporto esterno nell'ordine di avvio. Quindi selezionare "salva ed esci" nella scheda finale. Ciò riavvierà il PC nel supporto.
5. Windows Setup, diversamente dal solito, dovrebbe avviarsi prima del previsto richiedendo un po' di tempo in più.
6. Selezionare la tastiera e partizionare il disco cliccando su "elimina" per ogni partizione, e successivamente su "nuovo".
7. Il setup dovrebbe installare Windows.
8. Il PC dovrebbe riavviarsi. Poi verrà avviato nella schermata di rilevazione dei dispositivi. Se dovessero apparire finestre di PowerShell, è normale e non bisogna interferire con ciò, o si rischierebbe di bloccare il PC. Questa schermata durerà più del normale. NON RIAVVIARE PER ALCUN MOTIVO!
9. All'avvio dell'OOBE, impostare il PC. Si noterà subito che alcune impostazioni mancheranno, è normale ed è una delle feature della iso personalizzata.
10. Apparirà una finestra, premere "OK". Premere "OK" anche a quella seguente. Fanno parte dell'attivazione della copia.

## Aggiornamento
Un aggiornamento a LightEleven non è stato ancora testato. PROVATECI A VOSTRO RISCHIO E PERICOLO!
1. Flashare il file iso(Installazione 1 e 2).
2. Avviare il sistema Windows preinstallato.
3. Avviare explorer e recarsi nel supporto di archiviazione di massa.
4. Avviare setup.exe e seguire le istruzioni.
5. Si dovrebbe avere un sistema LightEleven pronto.

## Attivazione sfondo
Purtroppo, nel file autounattend.xml ho fatto un errore!
Per correggerlo, andare fino in basso e cercare la riga
```
return [System.IO.File]::ReadAllBytes( "C:\Windows\Web\Wallpapers\Flusso\img32.jpg" );
```
e sostituire con
```
return [System.IO.File]::ReadAllBytes( "C:\Windows\Web\Wallpaper\Flusso\img32.jpg" );
```
