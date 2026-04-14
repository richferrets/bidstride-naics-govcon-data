# NAICS Codes + State Contracting Rules Data

**168 NAICS codes** commonly used in government contracting + **21 state contracting rules** — free, open source, structured JSON.

## What's Included

### NAICS Codes (`naics-codes.json`)

168 NAICS codes most relevant to government contracting, each with:
- Code number (e.g., `541512`)
- Title
- Description (government contracting context)
- URL slug

### State Contracting Rules (`state-contracting-rules/`)

21 states with detailed procurement rules:
- Business and contractor licensing requirements
- State-specific certifications (DBE, MBE, WBE, SDVOSB equivalents)
- Procurement thresholds (micro, informal, formal bidding)
- Set-aside programs and percentage goals
- Protest procedures
- Prompt payment terms and interest rates
- Bonding requirements (bid, performance, payment)
- Insurance requirements
- Unique state rules

**States covered:** CA, NY, TX, FL, IL, GA, IN, LA, NV, ME, VA, MD, WA, NJ, CO, AZ, MA, MN, OR, HI, DC

## Usage

```javascript
const naics = require('./naics-codes.json');

// Find a NAICS code
const code = naics.find(n => n.code === '541512');
console.log(code.title); // "Computer Systems Design Services"

// Get state contracting rules
const ca = require('./state-contracting-rules/CA.json');
console.log(ca.procurementThresholds.formalBidding);
// "Above $100,000 (goods/services); above $250,000 (IT)"
```

## Data Accuracy

All state data has been fact-checked against government sources (.gov websites, state procurement codes, official statute databases). Data verified as of April 2026.

Known limitations:
- Some states have CPI-adjusted thresholds that change annually (LA, NJ, OR, AZ)
- Portal URLs may change as states migrate systems
- Run the freshness checker for latest status

## Interactive Tools

- Browse NAICS codes: [bidstride.com/tools/naics-finder](https://bidstride.com/tools/naics-finder)
- State contracting guides: [bidstride.com/states](https://bidstride.com/states)
- 13 free GovCon tools: [bidstride.com/tools](https://bidstride.com/tools)

All free, no signup required.

## License

NAICS codes are public domain (U.S. Census Bureau). State contracting rules are derived from public government sources. The structured JSON format is released under the [MIT License](LICENSE).

## About BidStride

[BidStride](https://bidstride.com) is a government contract intelligence platform with 13 free tools for small businesses. Built by a Navy veteran.
