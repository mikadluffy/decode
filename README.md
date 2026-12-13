# decode

your name is a code. this cracks it.

a free name + birthday decoder. put in your name, birthday, birth time and birth city (plus your hebrew name if you have one) and get:

- **numerology**: life path, expression, soul urge, personality, birthday gift, maturity and personal year (pythagorean)
- **chaldean name number**: for your birth name and for the name you actually go by
- **letter breakdown**: cornerstone, capstone, first vowel, hidden passion, karmic lessons
- **hebrew soul calendar**: your hebrew (lunar) birthday and when it next falls, your birth month's letter, tribe and sense from the sefer yetzirah, and the parasha of your birth week, decoded with gematria against your name
- **your chart**: sun, rising, moon, mercury → saturn (tropical), vedic sidereal moon + nakshatra, chinese animal, element and yin/yang
- **astrocartography**: your planetary lines projected onto the globe, and the cities where you'd thrive

**live → [mikadluffy.github.io/decode](https://mikadluffy.github.io/decode/)**

## systems used

| system | tradition |
|---|---|
| pythagorean numerology | greek |
| chaldean numerology | babylonian |
| tropical astrology | hellenistic (ptolemy, tetrabiblos) |
| sidereal astrology + nakshatras | vedic / jyotish, lahiri ayanamsa |
| chinese zodiac, element, yin/yang | sexagenary cycle, solar year from lichun |
| sefer yetzirah months, gematria | kabbalah |
| hebrew calendar + weekly parasha | jewish lunisolar calendar |
| astrocartography | jim lewis |

## how it works

one html file, no backend, no build step.

- planet positions come from [astronomy-engine](https://github.com/cosinekitty/astronomy), computed in your browser
- hebrew dates and the parasha schedule come from [hebcal](https://github.com/hebcal/hebcal-es6) (diaspora schedule, or israel's if you were born there)
- the hebrew day starts at sunset: if you were born after sunset at your birthplace, your hebrew birth date moves to the next day
- adar rules: born in adar in a regular year → your birthday falls in adar ii in a leap year
- birth cities: 64,000+ cities from [geonames](https://www.geonames.org) (cc by 4.0, via all-the-cities) with timezones from geo-tz, in `lib/cities.json`, searched in your browser
- birth time is converted to UTC with the city's real historical timezone (daylight saving included)
- rising sign uses the standard ascendant formula from local sidereal time and obliquity of the ecliptic
- astrocartography lines: MC/IC where a planet's right ascension matches local sidereal time, AC/DC from the hour angle where the planet crosses the horizon at each latitude

## privacy

- your name, birthday, birth time, birth city and hebrew name are decoded **on your device** and never sent anywhere. there's no backend and no database.
- there's no email box, sign-up or account. nothing you type is collected.
- the visit counter ([goatcounter](https://www.goatcounter.com)) is cookie-free and only counts events like "ran a reading", never what you typed.
- the calculation libraries are hosted in this repo (`lib/`), so nothing about you goes to a third-party script.

## install it like an app

open the site on your phone:
- **iphone:** safari → share → add to home screen
- **android:** chrome → "add decode to my home screen" button (or menu → install app)

it opens full screen and works offline after the first visit (`manifest.webmanifest` + `sw.js`).

## coming

this is chapter one of **the reality code**, a book on decoding your name and your reality, and an app that goes deeper.

built by **michaela lallouz** ([@mikadontlouz](https://x.com/mikadontlouz))

---

for reflection and fun, not life, legal or money advice.
