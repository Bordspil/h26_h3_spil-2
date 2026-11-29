```python
from machine import Pin, PWM, SoftI2C
from neopixel import NeoPixel
from time import sleep_ms
from random import randint
from i2c_lcd import I2cLcd

# Takkar fyrir leikmann 1 (pinnar 1, 2, 3, 9) — Pin.PULL_UP er notað svo pinninn haldist hár (1) þar til ýtt er á takka sem tengir hann til jarðar (0).
p1_1 = Pin(1, Pin.IN, Pin.PULL_UP)
p1_2 = Pin(2, Pin.IN, Pin.PULL_UP)
p1_3 = Pin(3, Pin.IN, Pin.PULL_UP)
p1_4 = Pin(9, Pin.IN, Pin.PULL_UP)

# Takkar fyrir leikmann 2 (pinnar 10, 11, 12, 13) — sömu innri upphalarviðnám og hjá leikmanni 1 til að komast hjá fljótandi (óáreiðanlegum) merkingum.
p2_1 = Pin(10, Pin.IN, Pin.PULL_UP)
p2_2 = Pin(11, Pin.IN, Pin.PULL_UP)
p2_3 = Pin(12, Pin.IN, Pin.PULL_UP)
p2_4 = Pin(13, Pin.IN, Pin.PULL_UP)

# Ljós á tökkum (pinnar 14, 17, 21, 35, 36, 37, 38, 39) — skilgreind sem úttak (Pin.OUT) svo kóðinn geti kveikt og slökkt á hverju ljósi fyrir sig.
ljos1 = Pin(14, Pin.OUT)
ljos2 = Pin(17, Pin.OUT)
ljos3 = Pin(21, Pin.OUT)
ljos4 = Pin(35, Pin.OUT)
ljos5 = Pin(36, Pin.OUT)
ljos6 = Pin(37, Pin.OUT)
ljos7 = Pin(38, Pin.OUT)
ljos8 = Pin(39, Pin.OUT)

# Hátalari á pinna 48 — PWM er notað til að stjórna tíðni (tónhæð) og duty cycle (hljóðstyrk/púlsbreidd). Duty er sett á 0 í upphafi svo hann pípi ekki strax.
hatalari = PWM(Pin(48))
hatalari.duty(0)

# LED-rima (NeoPixel) á pinna 47 með 45 ljósum — geymt í breytu svo sama talan sé notuð á öllum stöðum í kóðanum.
fjoldi_led = 45
strip = NeoPixel(Pin(47, Pin.OUT), fjoldi_led)

# LCD-skjár með I2C á pinnum SDA=40 og SCL=42 — 0x27 er algengt I2C-vistfang á skjánum og 2x16 táknar 2 línur með 16 stöfum í hverri línu.
i2c = SoftI2C(sda=Pin(40), scl=Pin(42), freq=400000)
lcd = I2cLcd(i2c, 0x27, 2, 16)

# Listar yfir takka og ljós — auðvelda að fletta upp réttum pinna með númeri (index) í stað þess að skrifa mörg sérstök if-skilyrði.
p1_takkar = [p1_1, p1_2, p1_3, p1_4]
p2_takkar = [p2_1, p2_2, p2_3, p2_4]
allir_takkar = [p1_1, p1_2, p1_3, p1_4, p2_1, p2_2, p2_3, p2_4]
ljos_listi = [ljos1, ljos2, ljos3, ljos4, ljos5, ljos6, ljos7, ljos8]

# Listi með textastöfum fyrir tölur — gerir kleift að birta stigin á skjánum og í prentun án þess að breyta tölum í strengi á annan hátt.
tolur = ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10"]

# Ytri lykkja sem heldur leiknum gangandi endalaust svo ný umferð geti byrjað eftir að sú fyrri klárast.
while True:
    # Slekkur á öllum 8 takkaljósum í upphafi umferðar til að tryggja að ekkert ljós sé óvart kveikt frá síðasta leik.
    i = 0
    while i < 8:
        ljos_listi[i].value(0)
        i += 1

    # Núllstillir alla 45 díóðurnar á LED-rimunni og sendir gögnin út með write() svo breytingin sjáist.
    i = 0
    while i < fjoldi_led:
        strip[i] = (0, 0, 0)
        i += 1
    strip.write()

    # Tryggir að hátalarinn sé þaggaður áður en kynningin hefst.
    hatalari.duty(0)

    # Kynning (intro) á LCD-skjá — hreinsar skjáinn fyrst svo gamall texti frá fyrri leik blandist ekki við nýjan texta.
    lcd.clear()
    lcd.move_to(0, 0)
    lcd.putstr("Smelltu fyrst!")
    lcd.move_to(0, 1)
    lcd.putstr("Byrja")

    # Hlaupandi blátt ljós eftir öllum 45 díóðunum til að gefa merki um að kynning sé í gangi og leikurinn sé að fara af stað.
    i = 0
    while i < fjoldi_led:
        strip[i] = (0, 150, 255)
        strip.write()
        sleep_ms(20)
        strip[i] = (0, 0, 0)
        strip.write()
        i += 1

    # Kveikir grænt ljós á allri rimunni til að sýna að undirbúningi er að ljúka og leikmenn eigi að vera tilbúnir.
    i = 0
    while i < fjoldi_led:
        strip[i] = (0, 255, 100)
        strip.write()
        i += 1

    # Spilar stuttan kynningartón í hátalaranum og slekkur svo á honum aftur með duty(0).
    hatalari.freq(700)
    hatalari.duty(512)
    sleep_ms(220)
    hatalari.duty(0)

    # Slekkur á öllum takkaljósum eftir kynninguna svo leikmenn ruglist ekki á kynningarljósi og eiginlegu spilamerki.
    i = 0
    while i < 8:
        ljos_listi[i].value(0)
        i += 1

    # Slekkur á öllum 45 NeoPixel-ljósunum eftir kynninguna svo riman sé tilbúin fyrir næstu stöðu.
    i = 0
    while i < fjoldi_led:
        strip[i] = (0, 0, 0)
        i += 1
    strip.write()

    # Báðir leikmenn byrja með 1 stig samkvæmt reglum og sigurvegari er 0 þar til einhver vinnur eða tapar.
    stig1 = 1
    stig2 = 1
    sigurvegari = 0

    # Sýnir upphafsstöðu stiganna á LCD-skjánum og í terminal áður en fyrsta lotan byrjar.
    lcd.clear()
    lcd.move_to(0, 0)
    lcd.putstr("Byrja")
    lcd.move_to(0, 1)
    lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])
    print("Byrja! Badir byrja med 1 stig.")
    sleep_ms(1200)

    # Aðallykkja leiksins — heldur áfram meðan hvorugur leikmaður er kominn í 10 stig og enginn hefur tapað á 0 stigum.
    while stig1 < 10 and stig2 < 10 and sigurvegari == 0:
        # Slembin bið á milli lota svo leikmenn geti ekki giskað nákvæmlega á hvenær næsta ljós kviknar.
        sleep_ms(randint(800, 2200))

        # Velur eitt ljós af handahófi (0 til 7) og kveikir á því til að gefa merki um hvaða takka á að smella á.
        val = randint(0, 7)
        ljos_listi[val].value(1)

        # Slembinn svartími í millisekúndum sem ræður því hversu lengi ljósið er kveikt í þessari lotu.
        svar_timi = randint(600, 1400)
        timi = 0

        # Breytingar (fánar) til að halda utan um hvort einhver ýti rétt eða rangt í lotunni.
        rett_p1 = False
        rett_p2 = False
        rangt_p1 = False
        rangt_p2 = False

        # Athugar takkana í litlum skrefum (10 ms) þar til svar_timi er liðinn eða einhver ýtir á takka.
        while timi < svar_timi:
            # Gildið 0 þýðir að takki er niðri vegna PULL_UP-uppsetningarinnar.
            if p1_takkar[val].value() == 0:
                rett_p1 = True
                break
            if p2_takkar[val].value() == 0:
                rett_p2 = True
                break

            # Fer yfir takka leikmanns 1 til að athuga hvort hann ýti á annan takka en þann sem lýsir (rangt svar).
            k = 0
            while k < 4:
                if k != val and p1_takkar[k].value() == 0:
                    rangt_p1 = True
                    break
                k += 1
            if rangt_p1:
                break

            # Fer yfir takka leikmanns 2 til að athuga hvort hann ýti á rangan takka á meðan ljósið er á.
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

        # Slekkur á ljósinu um leið og lotunni lýkur svo leikmenn sjái að lotan er búin.
        ljos_listi[val].value(0)

        # Ef leikmaður 1 ýtti rétt fyrstur fær hann +1 stig og hærri jákvæðan tón.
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

        # Ef leikmaður 2 ýtti rétt fyrstur fær hann +1 stig og skýr skilaboð á skjáinn.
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

        # Ef leikmaður 1 ýtti á rangan takka tapar hann ef hann er á 0 stigum, annars missir hann 1 stig.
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

        # Ef leikmaður 2 ýtti á rangan takka tapar hann ef hann er á 0 stigum, annars missir hann 1 stig.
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

        # Ef tíminn rann út án þess að nokkur ýtti á takka missa báðir 1 stig (eða tapa ef þeir eru á 0).
        else:
            print("Of seint! Badir missa 1 stig")
            if stig1 <= 0:
                stig1 = 0
                sigurvegari = 2
            else:
                stig1 -= 1

            # Athugar leikmann 2 aðeins ef sigurvegari hefur ekki þegar verið ákveðinn í þessari lotu.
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

        # Bíður þar til allir takkar eru slepptir svo einn langur takkasmellur telji ekki í næstu lotu.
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

        # Stutt hlé á milli lota svo leikmenn nái að lesa skjáinn og búa sig undir næsta ljós.
        sleep_ms(400)

    # Ef leikurinn kláraðist vegna þess að annar hvor náði 10 stigum er sigurvegarinn skráður hér.
    if sigurvegari == 0:
        if stig1 >= 10:
            sigurvegari = 1
        elif stig2 >= 10:
            sigurvegari = 2

    # Birta lokaniðurstöðu á LCD-skjá og í terminal svo augljóst sé hver vann leikinn.
    lcd.clear()
    lcd.move_to(0, 0)
    if sigurvegari == 1:
        print("Leikmadur 1 vann!")
        lcd.putstr("Leikmadur 1 vann!")
    else:
        print("Leikmadur 2 vann!")
        lcd.putstr("Leikmadur 2 vann!")

    # Sýnir lokastig beggja leikmanna á neðri línu skjásins.
    lcd.move_to(0, 1)
    lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])

    # Kveikir gult sigurhljóðljós á öllum 45 díóðunum á LED-rimunni til að fagna sigri.
    i = 0
    while i < fjoldi_led:
        strip[i] = (255, 200, 0)
        i += 1
    strip.write()

    # Spilar stutta sigurröð af tónum í hátalaranum og slekkur svo á honum.
    for tidni in [523, 659, 784, 1046]:
        hatalari.freq(tidni)
        hatalari.duty(512)
        sleep_ms(150)
    hatalari.duty(0)

    # Bíður í 2 sekúndur áður en lykkjan byrjar upp á nýtt og ræsir næsta leik.
    sleep_ms(2000)
```
