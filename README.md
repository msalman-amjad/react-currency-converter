# React Currency Converter

A small React and Vite app that converts an amount between currencies. Choose the source and destination currencies, enter an amount, and convert or swap the pair.

## Run locally

Use Node.js 22.12 or newer and npm.

```sh
npm ci
npm run dev
```

Open the URL printed by Vite. Run `npm run build` to generate the static build, `npm run preview` to preview it, or `npm run lint` to check the source.

## How rates are loaded

[useCurrencyInfo.js](src/hooks/useCurrencyInfo.js) fetches rates from the public [Currency API dataset](https://github.com/fawazahmed0/exchange-api) via jsDelivr. Conversions require internet access and use the returned reference rates. [App.jsx](src/App.jsx) manages the selected currencies and amounts.
