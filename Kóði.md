```python
# Sækir vélbúnaðarklasa úr machine-einingunni: Pin fyrir pinna, PWM fyrir hljóðmerki og SoftI2C fyrir I2C-samskipti.
from machine import Pin, PWM, SoftI2C
# Sækir NeoPixel-klasann til að stjórna stafrænum RGB LED-ljósum.
from neopixel import NeoPixel
# Sækir sleep_ms-fallið til að gera bið í millisekúndum.
from time import sleep_ms
# Sækir randint-fallið til að velja slembnar heiltölur innan ákveðins bils.
from random import randint
# Sækir I2cLcd-klasann til að skrifa texta á LCD-skjá um I2C.
from i2c_lcd import I2cLcd

# Skilgreinir 4 takka fyrir leikmann 1 sem innganga með innri upphalarviðnámi (Pin.PULL_UP), þannig að gildið er 1 óýtt og 0 þegar ýtt er á takka.
p1_1 = Pin(1, Pin.IN, Pin.PULL_UP)
p1_2 = Pin(2, Pin.IN, Pin.PULL_UP)
p1_3 = Pin(3, Pin.IN, Pin.PULL_UP)
p1_4 = Pin(9, Pin.IN, Pin.PULL_UP)

# Skilgreinir 4 takka fyrir leikmann 2 á sama hátt og hjá leikmanni 1.
p2_1 = Pin(10, Pin.IN, Pin.PULL_UP)
p2_2 = Pin(11, Pin.IN, Pin.PULL_UP)
p2_3 = Pin(12, Pin.IN, Pin.PULL_UP)
p2_4 = Pin(13, Pin.IN, Pin.PULL_UP)

# Skilgreinir 8 úttakspinna fyrir ljósin í tökkunum svo hægt sé að kveikja og slökkva á hverju ljósi með value(1) eða value(0).
ljos1 = Pin(14, Pin.OUT)
ljos2 = Pin(17, Pin.OUT)
ljos3 = Pin(21, Pin.OUT)
ljos4 = Pin(35, Pin.OUT)
ljos5 = Pin(36, Pin.OUT)
ljos6 = Pin(37, Pin.OUT)
ljos7 = Pin(38, Pin.OUT)
ljos8 = Pin(39, Pin.OUT)

# Tengir PWM-hljóðstýringu við hátalarann á pinna 48.
hatalari = PWM(Pin(48))
# Setur duty cycle á 0 í upphafi svo hátalarinn gefi ekki frá sér hljóð strax.
hatalari.duty(0)

# Geymir fjölda díóða á LED-rimunni í breytu til að forðast endurtekningu á tölunni 45.
fjoldi_led = 45
# Býr til NeoPixel-hlutinn á pinna 47 með 45 díóðum og kallar breytuna neopixel.
neopixel = NeoPixel(Pin(47, Pin.OUT), fjoldi_led)

# Setur upp I2C-ráp með SDA á pinna 40, SCL á pinna 42 og 400 kHz hraða.
i2c = SoftI2C(sda=Pin(40), scl=Pin(42), freq=400000)
# Býr til LCD-skjáhlut á I2C-vistfangi 0x27 með 2 línum og 16 stöfum í línu.
lcd = I2cLcd(i2c, 0x27, 2, 16)

# Setur takka leikmanns 1 í lista til að auðvelda uppflettingu með númeri (0 til 3).
p1_takkar = [p1_1, p1_2, p1_3, p1_4]
# Setur takka leikmanns 2 í lista til að auðvelda uppflettingu með númeri (0 til 3).
p2_takkar = [p2_1, p2_2, p2_3, p2_4]
# Setur alla 8 takkana í einn lista svo hægt sé að athuga þá alla í sömu lykkju.
allir_takkar = [p1_1, p1_2, p1_3, p1_4, p2_1, p2_2, p2_3, p2_4]
# Setur öll 8 takkaljósin í lista svo hægt sé að velja ljós eftir slembitölu (0 til 7).
ljos_listi = [ljos1, ljos2, ljos3, ljos4, ljos5, ljos6, ljos7, ljos8]

# Geymir textastrengi fyrir tölurnar 0 til 10 til að birta stigin á skjánum.
tolur = ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10"]

# Endalaus ytri lykkja sem ræsir nýjan leik um leið og sá fyrri klárast.
while True:
    # Núllstillir teljarann i á 0 fyrir næstu lykkju.
    i = 0
    # Fer í gegnum öll 8 takkaljósin (númer 0 til 7).
    while i < 8:
        # Slekkur á ljósi númer i.
        ljos_listi[i].value(0)
        # Hækkar teljarann i um 1.
        i += 1

    # Núllstillir teljarann i á 0 fyrir LED-lykkjuna.
    i = 0
    # Fer í gegnum allar 45 díóðurnar á NeoPixel-rimunni.
    while i < fjoldi_led:
        # Stillir RGB-gildi díóðu i á (0, 0, 0) sem þýðir slökkt.
        neopixel[i] = (0, 0, 0)
        # Hækkar teljarann i um 1.
        i += 1
    # Sendir allar litabreytinar út á NeoPixel-rimuna í einu.
    neopixel.write()

    # Tryggir að hátalarinn sé þaggaður áður en kynningin hefst.
    hatalari.duty(0)

    # Hreinsar allan texta af LCD-skjánum.
    lcd.clear()
    # Færir bendilinn á dálk 0 í efstu línu (lína 0).
    lcd.move_to(0, 0)
    # Skrifar kynningartextann „Smelltu fyrst!“ á efstu línu.
    lcd.putstr("Smelltu fyrst!")
    # Færir bendilinn á dálk 0 í neðri línu (lína 1).
    lcd.move_to(0, 1)
    # Skrifar „Byrja“ á neðri línu.
    lcd.putstr("Byrja")

    # Byrjar bláa hlaupalykkju frá fyrstu díóðu til þeirrar síðustu.
    i = 0
    while i < fjoldi_led:
        # Kveikir blátt ljós (R=0, G=150, B=255) á díóðu i.
        neopixel[i] = (0, 150, 255)
        # Uppfærir LED-rimuna svo bláa ljósið sjáist.
        neopixel.write()
        # Bíður í 20 millisekúndur.
        sleep_ms(20)
        # Slekkur aftur á díóðu i svo ljósið virki hlaupandi.
        neopixel[i] = (0, 0, 0)
        # Uppfærir LED-rimuna eftir að slökkt er á díóðu i.
        neopixel.write()
        # Fer á næstu díóðu.
        i += 1

    # Kveikir grænt ljós á allri rimunni til að sýna að kynningunni sé að ljúka.
    i = 0
    while i < fjoldi_led:
        # Stillir RGB-lit díóðu i á grænan tón (0, 255, 100).
        neopixel[i] = (0, 255, 100)
        # Sendir litinn út á rimuna í hverju skrefi.
        neopixel.write()
        # Hækkar teljarann i um 1.
        i += 1

    # Stillir tónhæð (tíðni) hátalarans á 700 Hz fyrir kynningartóninn.
    hatalari.freq(700)
    # Kveikir á hljóðmerkinu með 512 í duty cycle (u.þ.b. hálfur styrkur á 10-bita kvarða).
    hatalari.duty(512)
    # Lætur tóninn hljóma í 220 millisekúndur.
    sleep_ms(220)
    # Slekkur á tóninum eftir kynninguna.
    hatalari.duty(0)

    # Slekkur á öllum 8 takkaljósum eftir kynninguna.
    i = 0
    while i < 8:
        ljos_listi[i].value(0)
        i += 1

    # Slekkur á öllum 45 NeoPixel-díóðunum eftir kynninguna svo leikurinn byrji á hreinni rimu.
    i = 0
    while i < fjoldi_led:
        neopixel[i] = (0, 0, 0)
        i += 1
    # Sendir núllstillinguna út á NeoPixel-rimuna.
    neopixel.write()

    # Setur upphafsstig leikmanns 1 á 1.
    stig1 = 1
    # Setur upphafsstig leikmanns 2 á 1.
    stig2 = 1
    # Setur sigurvegara á 0 til að tákna að enginn hafi unnið eða tapað enn.
    sigurvegari = 0

    # Hreinsar skjáinn áður en upphafsstig eru birt.
    lcd.clear()
    # Setur bendilinn efst til vinstri.
    lcd.move_to(0, 0)
    # Skrifar „Byrja“ á efstu línu.
    lcd.putstr("Byrja")
    # Færir bendilinn á neðri línu.
    lcd.move_to(0, 1)
    # Sýnir stöðu beggja leikmanna með því að sækja textastöfina úr tolur-listanum.
    lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])
    # Prentar byrjunarstöðu í terminal/serial-glugga.
    print("Byrja! Badir byrja med 1 stig.")
    # Bíður í 1200 ms (1,2 sekúndur) svo leikmenn sjái upphafsstöðuna.
    sleep_ms(1200)

    # Aðallykkja leiksins: heldur áfram á meðan hvorugur er kominn í 10 stig og sigurvegari er enn 0.
    while stig1 < 10 and stig2 < 10 and sigurvegari == 0:
        # Bíður í slembinn tíma milli 800 og 2200 ms á milli lota.
        sleep_ms(randint(800, 2200))

        # Velur slembið númer frá 0 til 7 sem táknar eitt af 8 takkaljósum.
        val = randint(0, 7)
        # Kveikir á völdu takkaljósi.
        ljos_listi[val].value(1)

        # Velur slembinn svartíma (hversu lengi ljósið er á) á milli 600 og 1400 ms.
        svar_timi = randint(600, 1400)
        # Núllstillir teljara fyrir liðinn tíma í lotunni.
        timi = 0

        # Núllstillir fánabreytur fyrir lotuna á False.
        rett_p1 = False
        rett_p2 = False
        rangt_p1 = False
        rangt_p2 = False

        # Athugar takkana í 10 ms skrefum á meðan liðinn tími er minni en svar_timi.
        while timi < svar_timi:
            # Athugar hvort leikmaður 1 hafi ýtt á réttan takka (gildið 0 vegna PULL_UP).
            if p1_takkar[val].value() == 0:
                # Skráir rétt svar hjá leikmanni 1.
                rett_p1 = True
                # Fer strax út úr tímalykkjunni.
                break
            # Athugar hvort leikmaður 2 hafi ýtt á réttan takka.
            if p2_takkar[val].value() == 0:
                # Skráir rétt svar hjá leikmanni 2.
                rett_p2 = True
                # Fer strax út úr tímalykkjunni.
                break

            # Byrjar lykkju til að athuga hvort leikmaður 1 ýti á annan af sínum 4 tökkum (rangt svar).
            k = 0
            while k < 4:
                # Ef takki k er ekki sá rétti (k != val) og er niðri (value() == 0).
                if k != val and p1_takkar[k].value() == 0:
                    # Skráir rangt svar hjá leikmanni 1.
                    rangt_p1 = True
                    # Fer út úr innri k-lykkjunni.
                    break
                # Hækkar k um 1.
                k += 1
            # Ef leikmaður 1 ýtti rangt er tímalykkjan einnig rofin.
            if rangt_p1:
                break

            # Byrjar lykkju til að athuga hvort leikmaður 2 ýti á rangan takka.
            k = 0
            while k < 4:
                if k != val and p2_takkar[k].value() == 0:
                    # Skráir rangt svar hjá leikmanni 2.
                    rangt_p2 = True
                    break
                k += 1
            # Ef leikmaður 2 ýtti rangt er tímalykkjan einnig rofin.
            if rangt_p2:
                break

            # Bíður í 10 ms á milli takkalestrar.
            sleep_ms(10)
            # Bætir 10 ms við heildartíma lotunnar.
            timi += 10

        # Slekkur á takkaljósinu um leið og lotunni lýkur.
        ljos_listi[val].value(0)

        # Grein sem keyrir ef leikmaður 1 svaraði rétt fyrstur.
        if rett_p1:
            # Bætir 1 stigi við stig1.
            stig1 += 1
            # Prentar stigagjöf í terminal.
            print("Leikmadur 1 far +1 stig")
            # Hreinsar LCD-skjáinn.
            lcd.clear()
            # Setur bendil efst til vinstri.
            lcd.move_to(0, 0)
            # Skrifar skilaboð um +1 stig fyrir leikmann 1.
            lcd.putstr("Leikmadur 1 +1!")
            # Færir bendil á neðri línu.
            lcd.move_to(0, 1)
            # Uppfærir stigatöflu á skjánum.
            lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])
            # Spilar jákvæðan tón á 850 Hz í 160 ms og slekkur svo á hátalaranum.
            hatalari.freq(850)
            hatalari.duty(512)
            sleep_ms(160)
            hatalari.duty(0)

        # Grein sem keyrir ef leikmaður 2 svaraði rétt fyrstur.
        elif rett_p2:
            # Bætir 1 stigi við stig2.
            stig2 += 1
            print("Leikmadur 2 far +1 stig")
            lcd.clear()
            lcd.move_to(0, 0)
            lcd.putstr("Leikmadur 2 +1!")
            lcd.move_to(0, 1)
            lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])
            # Spilar aðeins hærri jákvæðan tón á 950 Hz í 160 ms og slekkur svo.
            hatalari.freq(950)
            hatalari.duty(512)
            sleep_ms(160)
            hatalari.duty(0)

        # Grein sem keyrir ef leikmaður 1 ýtti á rangan takka.
        elif rangt_p1:
            # Ef leikmaður 1 er þegar á 0 stigum (eða lægra) tapar hann og leikmaður 2 vinnur.
            if stig1 <= 0:
                stig1 = 0
                sigurvegari = 2
                print("Leikmadur 1 var med 0 stig og tapar")
            # Annars missir leikmaður 1 eitt stig.
            else:
                stig1 -= 1
                print("Leikmadur 1 missir 1 stig")
            lcd.clear()
            lcd.move_to(0, 0)
            lcd.putstr("Leikmadur 1 -1!")
            lcd.move_to(0, 1)
            lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])
            # Spilar lágan villutón á 220 Hz í 280 ms og slekkur svo.
            hatalari.freq(220)
            hatalari.duty(512)
            sleep_ms(280)
            hatalari.duty(0)

        # Grein sem keyrir ef leikmaður 2 ýtti á rangan takka.
        elif rangt_p2:
            # Ef leikmaður 2 er á 0 stigum tapar hann og leikmaður 1 vinnur.
            if stig2 <= 0:
                stig2 = 0
                sigurvegari = 1
                print("Leikmadur 2 var med 0 stig og tapar")
            # Annars missir leikmaður 2 eitt stig.
            else:
                stig2 -= 1
                print("Leikmadur 2 missir 1 stig")
            lcd.clear()
            lcd.move_to(0, 0)
            lcd.putstr("Leikmadur 2 -1!")
            lcd.move_to(0, 1)
            lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])
            # Spilar lágan villutón á 220 Hz í 280 ms og slekkur svo.
            hatalari.freq(220)
            hatalari.duty(512)
            sleep_ms(280)
            hatalari.duty(0)

        # Grein sem keyrir þegar svar_timi rennur út án þess að nokkur ýti á takka.
        else:
            print("Of seint! Badir missa 1 stig")
            # Athugar stöðu leikmanns 1 við tímalok.
            if stig1 <= 0:
                stig1 = 0
                sigurvegari = 2
            else:
                stig1 -= 1

            # Athugar stöðu leikmanns 2 ef sigurvegari hefur ekki þegar verið ákveðinn.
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
            # Spilar tímalokstón á 260 Hz í 220 ms og slekkur svo.
            hatalari.freq(260)
            hatalari.duty(512)
            sleep_ms(220)
            hatalari.duty(0)

        # Bíður þar til allir takkar eru slepptir svo enginn takki sé enn niðri þegar næsta lota hefst.
        while True:
            # Gerir ráð fyrir að enginn takki sé niðri í upphafi athugunar.
            einhver_nidri = False
            t = 0
            # Fer yfir alla 8 takkana.
            while t < 8:
                # Ef takki t er niðri (gildi 0) er einhver_nidri sett á True.
                if allir_takkar[t].value() == 0:
                    einhver_nidri = True
                t += 1
            # Ef enginn takki er niðri er lykkjan rofin og haldið áfram.
            if not einhver_nidri:
                break
            # Bíður í 20 ms áður en takkarnir eru athugaðir aftur.
            sleep_ms(20)

        # Stutt 400 ms hlé á milli lota.
        sleep_ms(400)

    # Ef lykkjan endaði vegna þess að einhver náði 10 stigum (sigurvegari enn 0) er sigurvegarinn skráður hér.
    if sigurvegari == 0:
        if stig1 >= 10:
            sigurvegari = 1
        elif stig2 >= 10:
            sigurvegari = 2

    # Hreinsar skjáinn til að birta lokaniðurstöðu.
    lcd.clear()
    # Færir bendilinn efst til vinstri.
    lcd.move_to(0, 0)
    # Prentar og birtir sigurvegara 1 eða 2.
    if sigurvegari == 1:
        print("Leikmadur 1 vann!")
        lcd.putstr("Leikmadur 1 vann!")
    else:
        print("Leikmadur 2 vann!")
        lcd.putstr("Leikmadur 2 vann!")

    # Færir bendilinn á neðri línu til að sýna lokastig.
    lcd.move_to(0, 1)
    lcd.putstr("P1:" + tolur[stig1] + "  P2:" + tolur[stig2])

    # Kveikir gult/appelsínugult ljós (255, 200, 0) á öllum 45 díóðunum á NeoPixel-rimunni.
    i = 0
    while i < fjoldi_led:
        neopixel[i] = (255, 200, 0)
        i += 1
    # Sendir sigurlýsinguna út á NeoPixel-rimuna.
    neopixel.write()

    # Spilar fjóra sigurtóna í röð (523, 659, 784 og 1046 Hz), 150 ms hvern.
    for tidni in [523, 659, 784, 1046]:
        hatalari.freq(tidni)
        hatalari.duty(512)
        sleep_ms(150)
    # Slekkur á hátalaranum eftir sigurlagið.
    hatalari.duty(0)

    # Bíður í 2000 ms (2 sekúndur) áður en ytri while True-lykkjan byrjar nýjan leik.
    sleep_ms(2000)
```
