# Welcome to the DynOffPeakCharging wiki!

This app aims to dynamically control the Charge Amps Halo based on:
* End time - the time (today or next day) the connected car (VW ID.3) needs to be charged
* Charge - needed fill-up charge (kWh) to reach a defined level (x% of 100%)
* Price level - cheapest possible between now and end time (ex. fetched from Tibber)
