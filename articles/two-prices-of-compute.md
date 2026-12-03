---
title: The Two Prices of AI Compute
deck: Falling service prices and expensive capacity can coexist because they measure different markets.
category: Compute markets
date: 2026-12-03
---

A curious feature of the AI economy is that a cheaper answer from a model need not imply cheaper access to the machines producing it. The price of a generated token and the price of an accelerator-hour belong to different markets.

On 30 November 2026, Axios reported divergent trends in token prices and GPU rental prices. IDC's November analysis of AI infrastructure spending likewise describes strong demand for infrastructure and a changing mix of computing, storage and networking requirements. These reports concern different measurements and should not be combined into a single price index.

A service provider sells useful output, whereas a cloud operator may sell time on a specified machine. Software improvements, batching, caching, quantisation and changes in hardware utilisation can increase output per rented hour. A provider may consequently deliver lower prices even if its hourly rental cost has risen.

Demand complicates the relationship. Lower prices can encourage new uses, longer requests and greater volumes of automated work. The total quantity of computing purchased can rise while the price of a particular service falls. This is a familiar economic possibility, not a prediction that all efficiency improvements will increase energy consumption.

Capacity is also heterogeneous. An accelerator available for a few hours in one region is not an exact substitute for a tightly connected cluster reserved for months. A data-centre contract includes constraints on power, networking, maintenance, geographic access and reliability. Comparisons of advertised hourly prices omit much of this structure.

An illustrative calculation makes the distinction clear. If an hour of capacity costs ten units and produces one million useful tokens, the capacity cost is ten units per million tokens. If the hourly price rises to twelve but output doubles, that component falls to six units per million. The example excludes energy, staff, idle capacity and other operating expenses; it is not a market quotation.

The central observation is that the AI economy has several prices: hardware access, delivered output and completed work of a given quality. Changes in one cannot be interpreted without considering the others. A rising rental price and a falling token price are not, in themselves, contradictory.

## Sources

- [Axios, AI prices are soaring and crashing at the same time, 30 November 2026](https://www.axios.com/2026/11/30/ai-prices-tokens-markets)
- [IDC, AI Infrastructure Spending, 6 November 2026](https://www.idc.com/resource-center/blog/ai-infrastructure-spending-jumps-to-121-billion-in-q2-2026/)
- [MLCommons, benchmark results](https://results.mlcommons.org/)
