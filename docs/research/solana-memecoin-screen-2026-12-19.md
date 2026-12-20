Among the 20 public-source candidates screened for the trailing hour on 19 December 2026, **CATE ranked first (69.4/100), followed by USELESS (68.2) and JELLYJELLY (64.6)**. These are relative screen scores, not predictions. This is a clearly labeled non-GMGN, read-only report; no trades, wallet actions, or signing were performed.

The market snapshot was retrieved around 23:21–23:27 CET. The GeckoTerminal feed blends engagement, market activity, and pool-security signals, so it is not a pure volume leaderboard.[1] **No sampled public source provides labeled smart-money wallets or wallet-level net flows.** Buy/sell counts are aggregate activity proxies. RugCheck graph-network fields are reported separately and are not smart-money labels.[2] [4]

## Ranked candidates

H1 volume is DEX Screener’s highest-volume pair per token. Conservative liquidity is the lower of that pair’s liquidity and GeckoTerminal’s selected-pool reserve estimate. H1 change shows DEX Screener first and GeckoTerminal’s selected pool second. The displayed market values come from the providers’ snapshots.[1] [2]

| Rank | Token | Score / 100 | H1 volume | Conservative liquidity | H1 change: DEX / Gecko | Top 10 / largest owner* | RugCheck holders | RugCheck risk / LP locked |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | CATE | 69.4 | $63.8k | $1.265m | +1.8% / +1.5% | 17.9% / 3.4% | 447,146 | 1 / 81.3% |
| 2 | USELESS | 68.2 | $71.1k | $2.744m | -0.8% / +0.4% | 39.3% / 8.5% | 256,048 | 1 / 72.1% |
| 3 | JELLYJELLY | 64.6 | $1.613m | $2.586m | +13.7% / +15.8% | 91.0% / 44.5% | 146,167 | 55 / 96.7% |
| 4 | INSTAR | 61.6 | $231.1k | $55.7k | +38.0% / +26.1% | 23.9% / 4.9% | 6,751 | 1 / 63.7% |
| 5 | MIHAO | 59.0 | $44.3k | $269.8k | -0.8% / +1.4% | 25.1% / 5.7% | 82,223 | 1 / 70.2% |
| 6 | SIXM | 58.1 | $64.2k | $28.5k | -14.4% / -18.6% | 25.6% / 8.8% | 3,785 | 1 / 91.9% |
| 7 | BAWK | 57.3 | $55.8k | $38.0k | +7.1% / -10.9% | 25.7% / 7.4% | 5,268 | 1 / 81.4% |
| 8 | BELLA | 51.6 | $21.7k | $26.5k | +8.1% / +2.0% | 35.8% / 11.2% | 2,535 | 1 / 89.1% |
| 9 | WAGMI | 49.2 | $263.4k | $20.9k | +155.0% / -22.4% | 12.8% / 8.1% | 3,311 | 1 / 100.0% |
| 10 | TRENCHES | 48.7 | $29.1k | $18.1k | -10.3% / -16.3% | 35.9% / 12.5% | 1,719 | 1 / 93.4% |
| 11 | PEPEMAS | 41.7 | $22.2k | $24.9k | -12.5% / -10.4% | 55.7% / 10.0% | 1,449 | 59 / 100.0% |
| 12 | COAL | 41.5 | $102.4k | $9.8k | +4.5% / +28.2% | 45.2% / 21.7% | 2,100 | 1 / 100.0% |
| 13 | LIANGJIE | 39.0 | $5.083m | $164.9k | +19.8% / +19.7% | 91.6% / 85.0% | 2,058 | 52 / ~0% |
| 14 | SCHRO | 35.6 | $1.283m | $148.0k | +20.5% / +10.3% | 96.8% / 92.6% | 864 | 52 / ~0% |
| 15 | CATILITY | 35.3 | $245.5k | $7.0k | -66.2% / +29.5% | 42.5% / 28.5% | 2,947 | 33 / 100.0% |
| 16 | SANTAPEPE | 30.7 | $97.8k | $38.7k | +157.0% / +137.8% | 72.0% / 61.8% | 1,136 | 52 / ~0% |
| 17 | BULLIEVE | 25.7 | $1.270m | $49.1k | +621.0% / +541.2% | 44.0% / 33.8% | 2,127 | 52 / 0% |
| 18 | BUG | 25.6 | $34.5k | $19.5k | +377.0% / +295.5% | 76.3% / 58.6% | 1,055 | 43 / 100.0% |
| 19 | FOLIO | 22.7 | $5.0k | $10.3k | +21.5% / +11.7% | 77.2% / 53.5% | 3,755 | 14 / 24.6% |
| 20 | CARAMEL | 14.4 | $101.1k | $27.4k | +17,510% / +24.5% | 99.9% / 99.2% | 2,132 | 66 / ~0% |

*Top-holder figures estimate the ten largest reported owners and the largest reported owner from RugCheck’s returned top-20 token-account rows. Accounts were grouped by reported owner. The estimate can include pool-related accounts and does not establish beneficial ownership.[4] RugCheck risk is its normalized provider score, where lower is safer. Its documentation categorizes scores below about 21 as low, 21–40 as moderate, and above 40 as high risk.[5]

The relative score combines log-min-max normalized conservative liquidity (25%) and DEX H1 volume (20%), DEX pair buy share (10%), inverse estimated top-10 concentration (20%), inverse RugCheck normalized risk (15%), and reported LP locked percentage (10%). It then deducts points for volume/liquidity above 5x, extreme one-hour moves, and large GeckoTerminal/DEX Screener disagreements. Exact component values and penalties are in the accompanying CSV. The cohort is the first five pages (100 pools) of the one-hour GeckoTerminal Solana feed, deduplicated by mint and filtered for meme-like projects, reserve of at least $10,000, and H1 volume of at least $5,000.[1] These 20 names are the screened candidates from that bounded sample, not a global market ranking.

## Liquidity, holders, activity, and risk

CATE had about $1.27m conservative liquidity and a 17.9% estimated top-10 share. Its DEX H1 pair volume was about $63.8k. USELESS had the deepest conservative liquidity at about $2.74m, but H1 volume was about $71k. JELLYJELLY had the largest H1 volume among the top three, at about $1.61m, alongside a 91.0% estimated top-10 share and a 44.5% largest-owner estimate.

INSTAR had a 23.9% top-10 estimate and a RugCheck score of 1, with about $55.7k conservative liquidity and turnover near 4.2x liquidity. MIHAO had about $269.8k liquidity but modest pair volume of $44.3k. SIXM showed a 14.4% DEX H1 decline. BAWK’s DEX price change was positive while GeckoTerminal’s was negative.

LIANGJIE and SCHRO combined large H1 volume with estimated top-10 concentrations of 91.6% and 96.8%, respectively, and virtually no LP locked. CARAMEL’s estimated top-10 share was 99.9%, its largest-owner estimate was 99.2%, and LP lock was effectively zero. Its DEX Screener price change (+17,510%) sharply diverged from GeckoTerminal (+24.5%).

BULLIEVE had 0% LP locked, turnover near 25.9x conservative liquidity, and a one-hour move above 500% on both sources. CATILITY had only about $7k conservative liquidity, turnover near 35x, and opposite-sign one-hour changes (-66.2% DEX Screener versus +29.5% GeckoTerminal). PEPEMAS carried RugCheck’s “creator history of rugged tokens” warning. RugCheck flagged unlocked LP and low LP-provider counts for LIANGJIE, SCHRO, SANTAPEPE, BULLIEVE, and CARAMEL.[4] [5]

Provider readings diverged most sharply for WAGMI (+155% DEX Screener versus -22.4% GeckoTerminal), CATILITY, CARAMEL, and FOLIO. FOLIO’s selected GeckoTerminal pool differed from the DEX Screener pair; GeckoTerminal showed about $143.5k H1 volume across sampled pools while the selected DEX pair showed about $5.0k. The metrics can differ because of pool coverage, aggregation, timing, or feed quality. The report retains both values rather than choosing one without evidence.

RugCheck reported 5,897 graph-insider accounts for CATE and 6,687 for USELESS. The detailed CATE report included five transfer-network and three trade-network entries; USELESS had two transfer-network entries. Other graph-insider readings included 285 accounts for JELLYJELLY, 143 for INSTAR, and 85 for SIXM, with their detailed network entries labeled as transfers. These are provider graph detections, not wallet-quality or smart-money labels. The returned top-20 rows carried no `insider` tags for these candidates. RugCheck reported the mint and freeze authorities revoked for all 20 tokens.[4]

RugCheck’s free tier uses cached reports, allows up to three requests per second, and excludes pools below $1,000 liquidity from its analysis.[3] [4] The holder counts and LP-lock estimates are therefore provider snapshots. Public Solana RPC largest-account calls are documented as returning 429; a read-only test against the shared PublicNode service returned 403 for indexed queries without a personal token.[6] [7]

## Smart-money activity

The sampled sources provide pool-level buy and sell counts, but not labeled smart-money wallets or wallet-level net flows.[1] [2] Those counts show transaction activity only. RugCheck’s graph detections are a separate provider signal and are not a substitute for tagged smart-money activity.

## References

[1]: https://docs.coingecko.com/reference/trending-pools-list "GeckoTerminal Trending Pools API"
[2]: https://docs.dexscreener.com/api/reference "DEX Screener API reference"
[3]: https://rugcheck.xyz/api "RugCheck API overview"
[4]: https://fluxrpc.com/docs/rugcheck/getTokenReport "RugCheck full token report documentation"
[5]: https://fluxrpc.com/docs/rugcheck "RugCheck risk scoring documentation"
[6]: https://solana.com/docs/rpc/http/gettokenlargestaccounts "Solana getTokenLargestAccounts documentation"
[7]: https://solana.publicnode.com/ "PublicNode Solana endpoint information"
[8]: https://api.geckoterminal.com/api/v2/networks/solana/trending_pools?duration=1h&include=base_token,quote_token,dex "Queried public GeckoTerminal one-hour endpoint"
[9]: https://api.rugcheck.xyz/v1/tokens/%7Bmint%7D/report "RugCheck full report endpoint"
[10]: https://api.rugcheck.xyz/v1/tokens/%7Bmint%7D/report/summary "RugCheck summary endpoint"

Retrieval times were 22:21:25–22:21:29 UTC for GeckoTerminal, 22:24:49 UTC for DEX Screener, 22:24:52–22:25:54 UTC for RugCheck full reports, and 22:26:35–22:27:33 UTC for RugCheck summaries on 19 December 2026. The accompanying CSV contains full mint addresses, score components and penalties, market values, holder estimates, authority status, graph-network fields, and pool/pair addresses. Data can change after retrieval.
