```python
# Flytur inn vélbúnaðarklasa úr machine: Pin fyrir stafræna pinna, PWM fyrir tónmerki og SoftI2C fyrir hugbúnaðarstýrt I2C-ráp.
from machine import Pin, PWM, SoftI2C
# Flytur inn NeoPixel til að stjórna stafrænu RGB-ljósarimunni á einum gagnapinna.
from neopixel import NeoPixel
# Flytur inn sleep_ms til að gera nákvæmar biðir í millisekúndum án þess að flækja tímastýringu leiksins.
from time import sleep_ms
# Flytur inn randint til að velja handahófskennd ljós og tímalengdir svo leikmenn geti ekki lært mynstur.
from random import randint
# Flytur inn I2cLcd til að senda texta á 2x16 LCD-skjáinn í gegnum I2C-tenginguna.
from i2c_lcd import I2cLcd

# Skilgreinir fjóra takka fyrir leikmann 1 sem innganga með Pin.PULL_UP; gildið er 1 í hvíld og 0 þegar takki er jarðtengdur við smell.
p1_1 = Pin(1, Pin.IN, Pin.PULL_UP)
p1_2 = Pin(2, Pin.IN, Pin.PULL_UP)
p1_3 = Pin(3, Pin.IN, Pin.PULL_UP)
p1_4 = Pin(9, Pin.IN, Pin.PULL_UP)

# Skilgreinir fjóra takka fyrir leikmann 2 á nákvæmlega sama hátt til að tryggja samræmi og áreiðanlegan takkalestur beggja vegna.
p2_1 = Pin(10, Pin.IN, Pin.PULL_UP)
p2_2 = Pin(11, Pin.IN, Pin.PULL_UP)
p2_3 = Pin(12, Pin.IN, Pin.PULL_UP)
p2_4 = Pin(13, Pin.IN, Pin.PULL_UP)

# Skilgreinir fjóra úttakspinna fyrir ljósin hjá leikmanni 1 (sæti 0–3 í p1_ljos).
ljos1 = Pin(14, Pin.OUT)
ljos2 = Pin(17, Pin.OUT)
ljos3 = Pin(21, Pin.OUT)
ljos4 = Pin(35, Pin.OUT)

# Skilgreinir fjóra úttakspinna fyrir ljósin hjá leikmanni 2 (sæti 0–3 í p2_ljos).
ljos5 = Pin(36, Pin.OUT)
ljos6 = Pin(37, Pin.OUT)
ljos7 = Pin(38, Pin.OUT)
ljos8 = Pin(39, Pin.OUT)

# Tengir PWM-hljóðstýringu við hátalarann á pinna 48 og stillir duty á 0 strax svo ekkert hljóð heyrist við ræsingu.
hatalari = PWM(Pin(48))
hatalari.duty(0)

# Geymir fjölda LED-díóða á NeoPixel-rimunni í einni breytu svo auðvelt sé að breyta tölunni á einum stað.
fjoldi_led = 45
# Stofnar NeoPixel-hlut á pinna 47 fyrir allar 45 díóðurnar.
neopixel = NeoPixel(Pin(47, Pin.OUT), fjoldi_led)

# Setur upp hugbúnaðarstýrt I2C-ráp á pinnum 40 (SDA) og 42 (SCL) á 400 kHz og tengir 2x16 LCD-skjá á vistfangi 0x27.
i2c = SoftI2C(sda=Pin(40), scl=Pin(42), freq=400000)
lcd = I2cLcd(i2c, 0x3f, 2, 16)

# Flokkar takka og ljós í sérlista fyrir hvorn leikmann (0–3) svo sama talan geti vísað í rétt ljós og réttan takka hjá hvorum um sig.
p1_takkar = [p1_1, p1_2, p1_3, p1_4]
p2_takkar = [p2_1, p2_2, p2_3, p2_4]
allir_takkar = [p1_1, p1_2, p1_3, p1_4, p2_1, p2_2, p2_3, p2_4]

p1_ljos = [ljos1, ljos2, ljos3, ljos4]
p2_ljos = [ljos5, ljos6, ljos7, ljos8]
öll_ljos = [ljos1, ljos2, ljos3, ljos4, ljos5, ljos6, ljos7, ljos8]

# Geymir tölustafina 0 til 10 sem texta til að setja beint inn í LCD-skjátexta án óþarfa gerðarbreytinga.
tolur = ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10"]

# Ytri lykkja sem heldur forritinu gangandi endalaust svo ný viðureign hefjist sjálfkrafa eftir lok hvers leiks.
while True:
    # Slekkur á öllum átta takkaljósum í upphafi nýrrar viðureignar.
    i = 0
    while i < 8:
        öll_ljos[i].value(0)
        i += 1

    # Núllstillir allar 45 NeoPixel-díóðurnar á (0, 0, 0) og kallar á write() til að senda stöðuna út á rimuna.
    i = 0
    while i < fjoldi_led:
        neopixel[i] = (0, 0, 0)
        i += 1
    neopixel.write()

    # Tryggir að hátalarinn sé þögull áður en kynningarhljóð er spilað.
    hatalari.duty(0)

    # Hreinsar LCD-skjáinn og birtir kynningartexta á báðum línum áður en loturnar hefjast.
    lcd.clear()
    lcd.move_to(0, 0)
    lcd.putstr("Smelltu fyrst!")
    lcd.move_to(0, 1)
    lcd.putstr("Byrja")

    # Sendir bláa díóðu eftir allri rimunni eina í einu til að skapa kynningarhreyfingu.
    i = 0
    while i < fjoldi_led:
        neopixel[i] = (0, 150, 255)
        neopixel.write()
        sleep_ms(20)
        neopixel[i] = (0, 0, 0)
        neopixel.write()
        i += 1

    # Lýsir alla NeoPixel-rimuna græna til að gefa merki um að kynning sé að klárast.
    i = 0
    while i < fjoldi_led:
        neopixel[i] = (0, 255, 100)
        neopixel.write()
        i += 1

    # Spilar stuttan upphafstón á 700 Hz og slekkur síðan á hátalaranum með duty(0).
    hatalari.freq(700)
    hatalari.duty(512)
    sleep_ms(220)
    hatalari.duty(0)

    # Slekkur á öllum átta takkaljósum og hreinsar NeoPixel-rimuna eftir kynningu svo engin ruglingur verði.
    i = 0
    while i < 8:
        öll_ljos[i].value(0)
        i += 1

    i = 0
    while i < fjoldi_led:
        neopixel[i] = (0, 0, 0)
        i += 1
    neopixel.write()

    # Byrjar báða leikmenn á 1 stigi og heldur sigurvegara á 0 þar til sigur- eða tapskilyrði virkjast.
    stig1 = 1
    stig2 = 1
    sigurvegari = 0

    # Birtir upphafsstöðu stiganna á LCD-skjá og í úttaksglugga (serial) og bíður í 1,2 sekúndur.
    lcd.clear()
    lcd.move_to(0, 0)
    lcd.putstr("Byrja")
    lcd.move_to(0, 1)
    lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])
    print("Byrja! Badir byrja med 1 stig.")
    sleep_ms(1200)

    # Lotulykkja: keyrir á meðan hvorugur hefur náð 10 stigum og enginn hefur fallið út á 0 stigum.
    while stig1 < 10 and stig2 < 10 and sigurvegari == 0:
        # Slembin bið (300–1500 ms) á milli lota svo leikmenn geti ekki tímasett smell fyrirfram.
        sleep_ms(randint(300, 1500))

        # Velur slembið ljós (0–3) fyrir leikmann 1 og slembið ljós (0–3) fyrir leikmann 2, og kveikir á báðum.
        val1 = randint(0, 3)
        val2 = randint(0, 3)
        p1_ljos[val1].value(1)
        p2_ljos[val2].value(1)

        # Ákveður slembinn svartíma (500–1000 ms) fyrir lotuna, núllstillir tímamæli og endurstillir stöðufána.
        svar_timi = randint(500, 1000)
        timi = 0

        rett_p1 = False
        rett_p2 = False
        rangt_p1 = False
        rangt_p2 = False

        # Skannar takka beggja leikmanna í 10 ms þrepum á meðan svar_timi er ekki liðinn.
        while timi < svar_timi:
            # Athugar hvort leikmaður 1 ýtir á sinn eigin rétta takka (sæti val1).
            if p1_takkar[val1].value() == 0:
                rett_p1 = True
                break
            # Athugar hvort leikmaður 2 ýtir á sinn eigin rétta takka (sæti val2).
            if p2_takkar[val2].value() == 0:
                rett_p2 = True
                break

            # Fer í gegnum alla 4 takka (0–3) hjá leikmanni 1; ef hann ýtir á annan takka en val1 er það rangt svar.
            k = 0
            while k < 4:
                if k != val1 and p1_takkar[k].value() == 0:
                    rangt_p1 = True
                    break
                k += 1
            if rangt_p1:
                break

            # Fer í gegnum alla 4 takka (0–3) hjá leikmanni 2; ef hann ýtir á annan takka en val2 er það rangt svar.
            k = 0
            while k < 4:
                if k != val2 and p2_takkar[k].value() == 0:
                    rangt_p2 = True
                    break
                k += 1
            if rangt_p2:
                break

            # Bíður í 10 ms og bætir 10 ms við heildartíma lotunnar.
            sleep_ms(10)
            timi += 10

        # Slekkur á báðum virku takkaljósunum um leið og lotunni lýkur.
        p1_ljos[val1].value(0)
        p2_ljos[val2].value(0)

        # Leikmaður 1 fær +1 stig fyrir réttan takka, skjátexti uppfærist og jákvæður tónn (850 Hz) heyrist.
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

        # Leikmaður 2 fær +1 stig fyrir réttan takka, skjátexti uppfærist og tónn á 950 Hz heyrist.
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

        # Leikmaður 1 fær refsingu fyrir rangan takka: tapar strax ef hann er á 0 stigum, annars -1 stig.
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

        # Leikmaður 2 fær sömu refsingu ef hann ýtir á rangan takka.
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

        # Ef tíminn rennur út án viðbragða missa báðir 1 stig (eða tapa ef þeir eru þegar á 0 stigum).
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

        # Bíður eftir að öllum átta tökkum sé sleppt svo takki sem er enn haldið niðri telji ekki í næstu lotu.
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

        # Stutt 400 ms hlé á milli lota áður en næsta lota hefst.
        sleep_ms(400)

    # Ef leiknum lauk með því að annar hvor náði 10 stigum (frekar en 0-stiga tapi) er sigurvegari skráður.
    if sigurvegari == 0:
        if stig1 >= 10:
            sigurvegari = 1
        elif stig2 >= 10:
            sigurvegari = 2

    # Birtir sigurvegara og lokastig á LCD-skjá og í úttaksglugga.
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

    # Lýsir alla NeoPixel-rimuna gulu og spilar sigurstef til að fagna lokum leiksins.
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

    # Bíður í 2 sekúndur svo fagnaðarlokin sjáist og heyrist áður en ytri lykkjan byrjar nýjan leik.
    sleep_ms(2000)


```
