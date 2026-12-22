# Universal tissue calculator

A web page that estimates the relative permittivity (Eps) and conductivity (S/m) of tissue from 0.5 to 10 GHz after something is added to it, such as edema fluid, blood or fat.

Live site: https://sarthak150.github.io/resume/tissue-calculator/

## What it does

- **Calculator:** normal, mild, severe and custom cases, a table over a range of amounts, charts and the working.
- **Person and climate:** age, sex, air temperature and city humidity for skin; age, sex and height for lung.
- **Analytics and bulk data:** CSV upload, paste or combination builder (up to 20,000 rows), statistics, charts and downloads.

Everything runs in the browser. Data you enter is not sent to a server.

## Run it locally

Open `index.html` in a browser. There is nothing to install or build.

## Method

- Normal tissue values: Gabriel four-pole Cole-Cole parameters ([table](https://webnir.eu/04-Dosimetry/04-Gabriel.php?lang=gb)).
- Added material: mixed in proportion to volume.
- Lung: air is included with Maxwell's mixture formula, and resting air volume comes from the ECSC reference equation.
- City humidity: [1961 to 1990 yearly averages](https://currentresults.com/Weather/India/humidity-annual.php).

## Limits

These are model estimates for research, not measurements or a diagnosis. The mild and severe percentages, and the size of the age, temperature and humidity effects on skin, are assumptions. Edema fluid uses vitreous humour values as a stand-in.
