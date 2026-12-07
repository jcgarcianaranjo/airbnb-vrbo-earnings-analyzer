# Airbnb/Vrbo earnings report analyzer

A free tool for short-term rental hosts. Drop in the earnings export from Airbnb or Vrbo and see your revenue, the platform's service fees, taxes withheld and what was paid out, by month and by listing. It also lists every payout to look for in your bank, and flags any payout whose own numbers don't add up.

It reads:

- **Airbnb:** the CSV from Menu → Earnings → Transaction history.
- **Vrbo:** the payout report CSV.

It is one HTML file with no build step: open `index.html` in a browser, or press "Try an Airbnb sample" or "Try a Vrbo sample" to see it working.

## After the export

The analyzer reads one export, once. [Hosterling](https://hosterling.com) keeps the books for a short-term rental all year: Airbnb and Vrbo stays with their fees and taxes, every payout matched to the deposit in your bank, a live P&L for each property, and reports your accountant can use.

Also from Hosterling: the [free property profitability calculator](https://hosterling.com/free-online-property-profitability-calculator).

## License

MIT. Estimates only, not tax advice.
