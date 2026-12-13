# decode

your name is a code. this cracks it.

a free name + birthday decoder. put in your full birth name, birthday, birth time and birth city (plus your hebrew name if you have one) and get:

- **numerology**: life path, expression, soul urge, personality, birthday gift, maturity and personal year (pythagorean)
- **chaldean name number**: for your birth name and for the name you actually go by
- **letter breakdown**: cornerstone, capstone, first vowel, hidden passion, karmic lessons
- **hebrew soul calendar**: your hebrew (lunar) birthday and when it next falls, your birth month's letter, tribe and sense from the sefer yetzirah, and the parasha of your birth week, decoded with gematria against your name
- **your chart**: sun, rising, moon, mercury → saturn (tropical), vedic sidereal moon + nakshatra, chinese animal, element and yin/yang
- **astrocartography**: your planetary lines projected onto the globe, and the cities where you'd thrive

**live → [truthseeker22.github.io/decode](https://truthseeker22.github.io/decode/)**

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
- birth time is converted to UTC with the city's real historical timezone (daylight saving included)
- rising sign uses the standard ascendant formula from local sidereal time and obliquity of the ecliptic
- astrocartography lines: MC/IC where a planet's right ascension matches local sidereal time, AC/DC from the hour angle where the planet crosses the horizon at each latitude

your data stays in your browser.

## coming

this is chapter one of **the reality code**, a book on decoding your name and your reality, and an app that goes deeper.

built by **michaela lallouz** ([@mikadontlouz](https://x.com/mikadontlouz))

---

for reflection and fun, not life, legal or money advice.
