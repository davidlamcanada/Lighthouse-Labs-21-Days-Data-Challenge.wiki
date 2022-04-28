# Challenge 1 - Variables and Numbers (Easy)

Dot would like to travel to Europe. Help them get the cheapest flight combination based on these ticket prices and travel destinations.

Hint - Don't forget to include the layover time.

## First Leg:
* Vancouver - Toronto: 250 CAD, travel time 3.5 hours
* Vancouver - Ottawa: 280 CAD, travel time 4 hours
* Vancouver - Montreal: 240 CAD, travel time 4 hours
* Vancouver - Edmonton: 150 CAD, travel time 1.5 hours
* Vancouver - Calgary: 180 CAD, travel time 1 hour

***

## Second Leg:
* Ottawa - Berlin: 1350 CAD, layover: 3.5 hours, travel time 9 hours
* Montreal - London: 1300 CAD, layover: 2 hours, travel time 8 hours
* Edmonton - London: 1200 CAD, layover: 5 hours, travel time 10 hours
* Calgary - London: 1400 CAD, layover: 2.5 hours, travel time 10 hours
* Toronto - Munich: 990 CAD, layover: 1.5 hours, travel time 9.5 hours

***

value = price_paid / travel_time

***

## First Leg Price:
* van_tor_price = 250
* van_ott_price = 280
* van_mon_price = 240
* van_edm_price = 150
* van_cal_price = 180

***

## First Leg Travel Time:
* van_tor_travel_time = 3.5
* van_ott_travel_time = 4
* van_mon_travel_time = 4
* van_edm_travel_time = 1.5
* van_cal_travel_time = 1

***

## Second Leg Price:
* ott_ber_price = 1350
* mon_lon_price = 1300
* edm_lon_price = 1290
* cal_lon_price = 1400
* tor_mun_price = 990

***

## Second Leg Layover:
* ott_layover = 3.5
* mon_layover = 2
* edm_layover = 5
* cal_layover = 2.5
* tor_layover = 1.5

***

## Second Leg Travel Time:
* ott_ber_travel_time = 9
* mon_lon_travel_time = 8
* edm_lon_travel_time = 10
* cal_lon_travel_time = 10
* tor_mun_travel_time = 9.5

***

### What is the correct answer?
1. Vancouver --> Toronto --> Munich
2. Vancouver --> Edmonton --> London
3. Vancouver --> Ottawa --> Berlin
4. Vancouver --> Montreal --> London
5. Vancouver --> Calgary --> London
