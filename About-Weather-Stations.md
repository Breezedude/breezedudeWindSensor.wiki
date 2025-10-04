If you are looking for a weather/wind station suitable for paragliding sites, here is a technology and market overview to help you selecting the right one for you use case. All these station provide open/accessible data. I do not recommend station that submit data only to a input-only ecosystem like weatherunderground, windy or burnair.  
  
**But first some basics**

## Sensor Type
### Mechanical Cup Sensor
* ✅ simple
* ✅ very low power consumption
* ❌ vulnerable for freezing and hail
* ❌ limited bearing lifetime (with accuracy loss at end of life)
* ❌ minimum wind/inertia on gusts
* ❌ some costly for being lowest-tech

Commonly used types:
* Davis 6410

### Ultrasonic sensors
* ✅ robust, no moving parts, no wear
* ❌ vulnerable for freezing when not heated, but no damage
* ❌ mostly expensive

Commonly used types:
* Lufft, Thies, PCE (1000-2000€)
* Ecowitt

## Communication

To transmit collected weather data to the internet, an uplink is required. Available communication methods vary in range, power consumption, cost, and suitability for remote or mountainous terrain. Endpoints can be setup privately (WiFi, LoRa/FANET) or provided as a service by compaies (Cellular, Sigfox, Satellite) Below is a comparison of common options:

| Technology                | Range                            | Power Use   | Cost/year 💶 | Extendability in Mountains | Notes |
|--------------------------|----------------------------------|-------------|------------------|-----------------------------|-------|
| **Cellular 3G**          | Moderate (10–20 km from tower)   | ❌ High     | 10-100 €          | ❌ Poor – legacy network     | Being phased out in many regions. Not ideal for long-term use. |
| **Cellular 4G / LTE-M / NB-IoT** | Good (LTE-M/NB-IoT reach remote areas) | ✅ Medium / Low | 10-20 €           | ⚠️ Moderate – provider dependent | LTE-M & NB-IoT are optimized for IoT: better coverage and lower power than 4G. |
| **LoRa (FANET)**         | ✅ Long (5–20+ km line-of-sight) | ✅ Very Low | free          | ✅ High – mesh/relay possible | Ideal for off-grid, DIY networks in mountainous terrain. Needs own gateway(s). |
| **Sigfox**               | ✅ Long (~10 km urban / 40 km rural) | ✅ Very Low | ~10-30€           | ⚠️ Moderate – provider dependent | Requires existing Sigfox network |
| **WiFi**                 | ❌ Short (<100 m)                | ❌ High     | free          | ❌ Poor – needs infrastructure | Only usable near existing routers or access points. |
| **Satellite**      | ✅ good                | ❌ High/Medium     | currently high | ✅ not required | Not available yet, but could be an option in a few years |

### Summary

- ✅ **Best for off-grid / DIY**: **LoRa (FANET)** – no fees, excellent for mountainous areas
- ✅ **Best commercial plug-and-play**: **LTE-M / NB-IoT** – low power & low cost if coverage exists
- ❌ **Avoid**: **3G** (obsolete), **WiFi** (very limited range)
- ❌ **Cellular and Sigfox networks can not be easily/cost-efficiently extended**

## What tech to choose?
coming soon


## Market Overview

| Name       | Wind Sensor Type                 | Connectivity          | Power requirement     | available to buy, country | price | subsription cost | remarks |
|------------|-------------------------|-----------------------|-----------------------|------------------|-------|---------|---------|
| Holfuy     | Davis 6410       | 3G/NB-IoT| Solar | yes / out of stock, EU | ~1800€  |  IoT Sim Card   |  |
| Windbird   | Custom       | Sigfox | 3 year battery        | yes, FR             | [402€](https://shop.windbird.com/fr/accueil/1-anemometre-windbird-fox.html)      |  30€ / year       |         |
| GxAirCom   | Davis 6410, Ecowitt RF | FANET (LoRa) / 3G, 4G | Solar/ External power | no, DIY only     |       |         | free / cellular SIM ~10€        |
| Breezedude | Davis 6410, Ecowitt wired | FANET | Solar | yes, DE  | ~300€ | free |         |
| Windline   | Ultrasonic | WiFi/4G | external / Solar  | yes, CH | [1680 CHF](https://www.windline.ch/shop/windline-ultraschall-sensor/)      |  10 years incl.  |    |


### Other Stations 
(not in table as there are no details available or not commonly used)
* KOK/Skytech AWS3000, Windbox (4G)
* Davis Vantage Pro2. DIY Gateway or (very expensive) 4G gateway by Davis
* Custom solutions using hobbyist or professional sensors. DIY or custom engineered