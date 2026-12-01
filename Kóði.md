```python
# Flytur inn vélbúnaðarklasa úr machine: Pin fyrir stafræna pinna, PWM fyrir tónmerki og SoftI2C fyrir hugbúnaðarstýrt I2C-ráp.
from machine import Pin, PWM, SoftI2C
# Flytur inn NeoPixel-klasann til að stjórna stafrænu RGB-ljósarimunni með einfaldri vírun á einum gagnapinna.
from neopixel import NeoPixel
# Flytur inn sleep_ms til að gera nákvæmar biðir í millisekúndum án þess að flækja tímastýringu leiksins.
from time import sleep_ms
# Flytur inn randint til að búa til ófyrirsjáanlegar tafir og val á ljósum svo leikmenn geti ekki treyst á fast mynstur.
from random import randint
# Flytur inn I2cLcd-klasann til að senda texta á 2x16 LCD-skjáinn í gegnum I2C-tenginguna.
from i2c_lcd import I2cLcd

# Skilgreinir fjóra takka fyrir leikmann 1 sem innganga með Pin.PULL_UP; innri upphalarviðnámið heldur pinnanum háum (1) þar til takki jarðtengir hann (0) og kemur í veg fyrir fljótandi merki.
p1_1 = Pin(1, Pin.IN, Pin.PULL_UP)
p1_2 = Pin(2, Pin.IN, Pin.PULL_UP)
p1_3 = Pin(3, Pin.IN, Pin.PULL_UP)
p1_4 = Pin(9, Pin.IN, Pin.PULL_UP)

# Skilgreinir fjóra takka fyrir leikmann 2 á nákvæmlega sama hátt til að tryggja samræmi og áreiðanlegan takkalestur beggja vegna.
p2_1 = Pin(10, Pin.IN, Pin.PULL_UP)
p2_2 = Pin(11, Pin.IN, Pin.PULL_UP)
p2_3 = Pin(12, Pin.IN, Pin.PULL_UP)
p2_4 = Pin(13, Pin.IN, Pin.PULL_UP)

# Skilgreinir átta úttakspinna fyrir ljósin í tökkunum svo forritið geti kveikt og slökkt á hverju ljósi sjálfstætt.
ljos1 = Pin(14, Pin.OUT)
ljos2 = Pin(17, Pin.OUT)
ljos3 = Pin(21, Pin.OUT)
ljos4 = Pin(35, Pin.OUT)
ljos5 = Pin(36, Pin.OUT)
ljos6 = Pin(37, Pin.OUT)
ljos7 = Pin(38, Pin.OUT)
ljos8 = Pin(39, Pin.OUT)

# Tengir PWM-hljóðstýringu við hátalarann á pinna 48 til að móta tónhæð og hljóðstyrk; duty er núllstillt svo ekkert hljóð heyrist við ræsingu.
hatalari = PWM(Pin(48))
hatalari.duty(0)

# Geymir fjölda díóða á LED-rimunni í sérstakri breytu svo sama gildi sé notað alltaf og auðvelt sé að breyta því á einum stað.
fjoldi_led = 45
# Stofnar NeoPixel-hlut á pinna 47 fyrir allar 45 díóðurnar.
neopixel = NeoPixel(Pin(47, Pin.OUT), fjoldi_led)

# Setur upp I2C-ráp á pinnum 40 og 42 á 400 kHz hraða og tengir LCD-skjáinn á vistfanginu 0x27 með tvær línur og sextán stafi í línu.
i2c = SoftI2C(sda=Pin(40), scl=Pin(42), freq=400000)
lcd = I2cLcd(i2c, 0x27, 2, 16)

# Flokkar takka og ljós í lista svo hægt sé að vísa í réttan pinna með númeri í lykkjum í stað þess að endurtaka mörg skilyrði.
p1_takkar = [p1_1, p1_2, p1_3, p1_4]
p2_takkar = [p2_1, p2_2, p2_3, p2_4]
allir_takkar = [p1_1, p1_2, p1_3, p1_4, p2_1, p2_2, p2_3, p2_4]
ljos_listi = [ljos1, ljos2, ljos3, ljos4, ljos5, ljos6, ljos7, ljos8]

# Geymir tölustafina 0 til 10 sem texta til að setja beint inn í skjátexta á einfaldan og fyrirsjáanlegan hátt.
tolur = ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10"]

# Ytri lykkja sem heldur leiknum gangandi endalaust svo ný umferð hefjist sjálfkrafa eftir hverja viðureign.
while True:
    # Slekkur á öllum átta takkaljósum í upphafi umferðar til að engin ljós sitji eftir frá fyrri leik.
    i = 0
    while i < 8:
        ljos_listi[i].value(0)
        i += 1

    # Núllstillir allar 45 díóður á RGB-rimunni og kallar á write() til að senda nýja stöðu út á vélbúnaðinn.
    i = 0
    while i < fjoldi_led:
        neopixel[i] = (0, 0, 0)
        i += 1
    neopixel.write()

    # Tryggir þögn í hátalaranum áður en kynningarhljóð er spilað.
    hatalari.duty(0)

    # Hreinsar skjáinn og birtir kynningartexta á báðum línum svo leikmenn sjái að ný umferð er að hefjast.
    lcd.clear()
    lcd.move_to(0, 0)
    lcd.putstr("Smelltu fyrst!")
    lcd.move_to(0, 1)
    lcd.putstr("Byrja")

    # Sendir blátt ljós í gegnum alla rimuna eina díóðu í einu til að skapa hreyfingu sem vekur athygli í upphafi.
    i = 0
    while i < fjoldi_led:
        neopixel[i] = (0, 150, 255)
        neopixel.write()
        sleep_ms(20)
        neopixel[i] = (0, 0, 0)
        neopixel.write()
        i += 1

    # Lýsir alla rimuna græna til að gefa skýrt sjónrænt merki um að upphitun sé að ljúka.
    i = 0
    while i < fjoldi_led:
        neopixel[i] = (0, 255, 100)
        neopixel.write()
        i += 1

    # Spilar stuttan kynningartón á 700 Hz og slekkur síðan á hátalaranum með því að setja duty á 0.
    hatalari.freq(700)
    hatalari.duty(512)
    sleep_ms(220)
    hatalari.duty(0)

    # Slekkur á öllum takkaljósum og RGB-rimunni eftir kynninguna svo leikmenn ruglist ekki á kynningarljósum og eiginlegum vísbendingum.
    i = 0
    while i < 8:
        ljos_listi[i].value(0)
        i += 1

    i = 0
    while i < fjoldi_led:
        neopixel[i] = (0, 0, 0)
        i += 1
    neopixel.write()

    # Setur báða leikmenn á 1 stig við upphaf og heldur sigurvegara á 0 þar til skilyrði fyrir sigri eða tapi uppfyllast.
    stig1 = 1
    stig2 = 1
    sigurvegari = 0

    # Sýnir upphafsstöðu stiganna á LCD-skjá og í úttaksglugga svo leikmenn sjái byrjunarpunktinn.
    lcd.clear()
    lcd.move_to(0, 0)
    lcd.putstr("Byrja")
    lcd.move_to(0, 1)
    lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])
    print("Byrja! Badir byrja med 1 stig.")
    sleep_ms(1200)

    # Lotulykkja leiksins: heldur áfram á meðan hvorugur hefur náð 10 stigum og enginn hefur fallið úr leik á 0 stigum.
    while stig1 < 10 and stig2 < 10 and sigurvegari == 0:
        # Bíður í slembinn tíma (800–2200 ms) á milli lota til að gera viðbragðsprófið krefjandi.
        sleep_ms(randint(800, 2200))

        # Velur slembið ljós (0–7) og kveikir á því til að gefa til kynna hvaða takka á að smella á.
        val = randint(0, 7)
        ljos_listi[val].value(1)

        # Ákveður slembinn svartíma (600–1400 ms) fyrir lotuna og núllstillir tímamæli og stöðufána.
        svar_timi = randint(600, 1400)
        timi = 0

        rett_p1 = False
        rett_p2 = False
        rangt_p1 = False
        rangt_p2 = False

        # Skannar takkana í 10 ms þrepum þar til svar rennur inn eða tíminn er úti, sem gerir viðbragðstímann nákvæman án þess að yfirhlaða örgjörvann.
        while timi < svar_timi:
            # Gildið 0 merkir að takki sé niðri vegna PULL_UP; ef réttur takki er valinn skráist rétt svar og lykkjan klárast strax.
            if p1_takkar[val].value() == 0:
                rett_p1 = True
                break
            if p2_takkar[val].value() == 0:
                rett_p2 = True
                break

            # Athugar hvort leikmaður 1 ýtir á annan af sínum tökkum en þann sem er virkur, sem telst rangt svar.
            k = 0
            while k < 4:
                if k != val and p1_takkar[k].value() == 0:
                    rangt_p1 = True
                    break
                k += 1
            if rangt_p1:
                break

            # Athugar á sama hátt hvort leikmaður 2 ýtir á rangan takka á meðan ljósið logar.
            k = 0
            while k < 4:
                if k != val and p2_takkar[k].value() == 0:
                    rangt_p2 = True
                    break
                k += 1
            if rangt_p2:
                break

            sleep_ms(10)
            timi += 10

        # Slekkur á virka takkaljósinu um leið og lotunni lýkur til að gefa skýr lok lotunnar.
        ljos_listi[val].value(0)

        # Verðlaunar leikmann 1 með +1 stigi, uppfærir skjáinn og spilar jákvæðan tón á 850 Hz.
        if rett_p1:
            stig1 += 1
            print("Leikmadur 1 far +1 stig")
            lcd.clear()
            lcd.move_to(0, 0)
            lcd.putstr("Leikmadur 1 +1!")
            lcd.move_to(0, 1)
            lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])
            hatalari.freq(850)
            hatalari.duty(512)
            sleep_ms(160)
            hatalari.duty(0)

        # Verðlaunar leikmann 2 með +1 stigi, uppfærir skjáinn og spilar aðeins hærri tón á 950 Hz til aðgreiningar.
        elif rett_p2:
            stig2 += 1
            print("Leikmadur 2 far +1 stig")
            lcd.clear()
            lcd.move_to(0, 0)
            lcd.putstr("Leikmadur 2 +1!")
            lcd.move_to(0, 1)
            lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])
            hatalari.freq(950)
            hatalari.duty(512)
            sleep_ms(160)
            hatalari.duty(0)

        # Refsar leikmanni 1 fyrir rangan takka: hann tapar strax ef hann er á 0 stigum, annars dregst 1 stig frá.
        elif rangt_p1:
            if stig1 <= 0:
                stig1 = 0
                sigurvegari = 2
                print("Leikmadur 1 var med 0 stig og tapar")
            else:
                stig1 -= 1
                print("Leikmadur 1 missir 1 stig")
            lcd.clear()
            lcd.move_to(0, 0)
            lcd.putstr("Leikmadur 1 -1!")
            lcd.move_to(0, 1)
            lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])
            hatalari.freq(220)
            hatalari.duty(512)
            sleep_ms(280)
            hatalari.duty(0)

        # Refsar leikmanni 2 á sama hátt og leikmanni 1 ef hann ýtir á rangan takka.
        elif rangt_p2:
            if stig2 <= 0:
                stig2 = 0
                sigurvegari = 1
                print("Leikmadur 2 var med 0 stig og tapar")
            else:
                stig2 -= 1
                print("Leikmadur 2 missir 1 stig")
            lcd.clear()
            lcd.move_to(0, 0)
            lcd.putstr("Leikmadur 2 -1!")
            lcd.move_to(0, 1)
            lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])
            hatalari.freq(220)
            hatalari.duty(512)
            sleep_ms(280)
            hatalari.duty(0)

        # Ef tíminn rennur út án viðbragða missa báðir 1 stig (eða tapa ef þeir eru þegar á 0) svo lotan dragist ekki á langinn.
        else:
            print("Of seint! Badir missa 1 stig")
            if stig1 <= 0:
                stig1 = 0
                sigurvegari = 2
            else:
                stig1 -= 1

            if stig2 <= 0 and sigurvegari == 0:
                stig2 = 0
                sigurvegari = 1
            elif stig2 > 0:
                stig2 -= 1

            lcd.clear()
            lcd.move_to(0, 0)
            lcd.putstr("Of seint! -1 badir")
            lcd.move_to(0, 1)
            lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])
            hatalari.freq(260)
            hatalari.duty(512)
            sleep_ms(220)
            hatalari.duty(0)

        # Bíður eftir að öllum tökkum sé sleppt svo einn langur smellur telji ekki óvart í næstu lotu.
        while True:
            einhver_nidri = False
            t = 0
            while t < 8:
                if allir_takkar[t].value() == 0:
                    einhver_nidri = True
                t += 1
            if not einhver_nidri:
                break
            sleep_ms(20)

        # Gefur stutt 400 ms hlé á milli lota til að lesa stöðuna og búa sig undir næsta merki.
        sleep_ms(400)

    # Staðfestir sigurvegara ef leiknum lauk með því að annar hvor náði 10 stigum.
    if sigurvegari == 0:
        if stig1 >= 10:
            sigurvegari = 1
        elif stig2 >= 10:
            sigurvegari = 2

    # Birtir lokaniðurstöðu og lokastig á skjá og í úttaksglugga þegar leiknum lýkur.
    lcd.clear()
    lcd.move_to(0, 0)
    if sigurvegari == 1:
        print("Leikmadur 1 vann!")
        lcd.putstr("Leikmadur 1 vann!")
    else:
        print("Leikmadur 2 vann!")
        lcd.putstr("Leikmadur 2 vann!")

    lcd.move_to(0, 1)
    lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])

    # Lýsir alla LED-rimuna gulu og spilar sigurtóna til að fagna lokum leiksins áður en næsta umferð hefst.
    i = 0
    while i < fjoldi_led:
        neopixel[i] = (255, 200, 0)
        i += 1
    neopixel.write()

    for tidni in [523, 659, 784, 1046]:
        hatalari.freq(tidni)
        hatalari.duty(512)
        sleep_ms(150)
    hatalari.duty(0)

    # Bíður í tvær sekúndur svo fagnaðarlokin náist áður en allt endurstillist fyrir næsta leik.
    sleep_ms(2000)
```
