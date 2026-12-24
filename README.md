# USDT اور TRC20 کی بنیادی باتیں، سرکاری صفحات سے جانچی گئی

نیچے ہر سطر سرکاری صفحات (Tether، Tron، ایکسچینج ہیلپ پیج) سے پڑھی گئی ہے۔ "Not stated" کا مطلب ہے پڑھے گئے صفحات میں نہیں لکھا تھا؛ ہم اندازہ نہیں لگاتے۔

حدود بدلتی رہتی ہیں؛ یہ فہرست ہفتہ وار دوبارہ جانچی جاتی ہے۔

ہم ہفتہ وار دوبارہ جانچتے ہیں؛ تبدیلیاں Telegram چینل پر آتی ہیں:[USDT Pakistan Guide](https://t.me/+5qmNxm6jKDk5Y2Y1)

## حالیہ تبدیلیاں (سرکاری changelog)

### USDT runs on many blockchains

Tether issues USDT on several blockchains, including Tron (TRC20), Ethereum (ERC20), Solana and TON. Same coin, different roads: the network you pick when sending must match the one the receiver supports.

- **Official page:** [https://tether.to/en/supported-protocols/](https://tether.to/en/supported-protocols/)
- **The page says:** “TETHER tokens exist on multiple blockchains” / “TRC20 Token via Tron Blockchain” / “ERC20 Token via Ethereum Blockchain” / “Solana Token via Solana Blockchain” / “Ton Jetton via Ton Blockchain”
- **Checked:** 2026-12-17

### Wrong network = money at risk

Coins.ph warns that sending a token over a network it does not support can fail or be lost for good, and that funds sent as unsupported tokens cannot be recovered.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/16825824904473-Supported-Tokens-and-Networks-on-Coins-ph](https://support.coins.ph/hc/en-us/articles/16825824904473-Supported-Tokens-and-Networks-on-Coins-ph)
- **The page says:** “Sending unsupported tokens or using an unsupported network may result in failed transactions or permanent loss of funds.” / “Sending unsupported tokens will result in loss of funds as they cannot be recovered.”
- **Checked:** 2026-12-17

### What a Tron (TRC20) address looks like

A Tron wallet address as shown in wallets is 34 characters long and starts with the letter T.

- **Official page:** [https://developers.tron.network/docs/account](https://developers.tron.network/docs/account)
- **The page says:** “Base58Check — 34 characters starting with T”
- **Checked:** 2026-12-17

### No undo button

Coins.ph: once a crypto transaction is sent it is irreversible, and transactions cannot be cancelled once confirmed. Check the address and the network before you tap Confirm.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/900005937126-How-to-Send-Crypto-from-your-Coins-Wallet](https://support.coins.ph/hc/en-us/articles/900005937126-How-to-Send-Crypto-from-your-Coins-Wallet)
- **The page says:** “Once a transaction is sent, it is irreversible.” / “No, transactions in general are irreversible once confirmed.”
- **Checked:** 2026-12-17

### Sending USDT on Tron burns TRX unless you have Energy

On Tron, a TRC-20 token such as USDT is a smart contract, and every smart contract call consumes Energy on top of Bandwidth. Energy has no free quota: without staked or delegated TRX, the network burns TRX from the sender's wallet to pay. In a wallet you control, keep some TRX next to your USDT or the send can fail.

- **Official page:** [https://developers.tron.network/docs/resource-model](https://developers.tron.network/docs/resource-model)
- **Also:** [https://developers.tron.network/docs/trc20](https://developers.tron.network/docs/trc20)
- **The page says:** “Any smart contract implementing the required functions and events qualifies as a TRC-20 token” / “Smart contract calls additionally consume Energy.” / “Energy has no free quota — accounts must either stake (or receive delegated) TRX to obtain it, or rely on the TRX-burn fallback.”
- **Checked:** 2026-12-17

### Plain TRX sends can be free

Each activated Tron account gets 600 free Bandwidth, refilled gradually over 24 hours. A plain TRX transfer only needs Bandwidth, so small TRX sends often cost nothing; USDT sends also need Energy, which is never free.

- **Official page:** [https://developers.tron.network/docs/resource-model](https://developers.tron.network/docs/resource-model)
- **The page says:** “each activated account receives an allowance of 600 free Bandwidth. After use, the available allowance replenishes gradually over 24 hours and can be used again.” / “Energy has no free quota”
- **Checked:** 2026-12-17

### First send to a brand-new Tron address

Sending TRX to a Tron address that has never been used activates it: transfer TRX or a TRC-10 token from an existing account, and on Mainnet the sender pays an account creation fee of 1 TRX.

- **Official page:** [https://developers.tron.network/docs/account](https://developers.tron.network/docs/account)
- **The page says:** “There are two activation paths: Standard activation — Transfer TRX or TRC-10 tokens from an existing account to the new address, or call wallet/createaccount.” / “On Mainnet, the sender pays an account creation fee of 1 TRX. Standard activation cannot use free Bandwidth.”
- **Checked:** 2026-12-17

### Real USDT on Tron has one contract address

Tether lists one contract for USDT on Tron: TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t. Anyone can create a token called "USDT"; if a token in your wallet comes from any other contract, it is not Tether's USDT, whatever its name or logo says.

- **Official page:** [https://tether.to/en/supported-protocols/](https://tether.to/en/supported-protocols/)
- **The page says:** “USD₮ contract address: https://tronscan.org/\#/token20/TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t”
- **Checked:** 2026-12-17

### Nobody legit asks for your codes

Coins.ph says it and its employees will never ask for your password or OTP codes by email, text or call, and that your login details and verification codes should never be shared with anyone. The same goes for a wallet's seed phrase: whoever has it controls the wallet.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/360000221102-How-to-spot-phishing-emails](https://support.coins.ph/hc/en-us/articles/360000221102-How-to-spot-phishing-emails)
- **Also:** [https://support.coins.ph/hc/en-us/articles/202408060](https://support.coins.ph/hc/en-us/articles/202408060)
- **The page says:** “Coins.ph and its employees will NEVER ask for your password, OTP codes, and other personal information through email, text, or call.” / “should never be shared with anyone under any circumstances”
- **Checked:** 2026-12-17

### Treat a send like handing over cash

Coins.ph tells users to treat online transactions like cash payments and not to send money to someone they do not know or trust; it cannot revert a payment and return the funds.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/215996477](https://support.coins.ph/hc/en-us/articles/215996477)
- **The page says:** “Treat online transactions like cash payments. Do not send money to someone you do not know or trust.” / “We will not be able to revert the payment and return your funds since it works like virtual cash.”
- **Checked:** 2026-12-17

### Fake "task" jobs paid in USDT

Coins.ph warns about easy work-from-home offers (liking videos, rating products) that arrive through Viber, Telegram or social media. The first payouts come fast, often in USDT; then the "employer" asks for deposits to unlock bigger tasks, and the promised earnings can never be withdrawn. A real job pays you; it never asks you to pay to keep working.

- **Official page:** [https://www.coins.ph/en-ph/blog/user-advisory-coins-ph-urges-vigilance-against-fraudulent-schemes-as-yearly-scam-losses-for-filipinos-reach-billions](https://www.coins.ph/en-ph/blog/user-advisory-coins-ph-urges-vigilance-against-fraudulent-schemes-as-yearly-scam-losses-for-filipinos-reach-billions)
- **The page says:** “such as liking videos or rating products, arrive through Viber, Telegram or social media” / “often in the stablecoin USDT” / “asks for deposits to unlock bigger tasks” / “the promised earnings can never be withdrawn” / “A real job pays you; it never asks you to pay to keep working.”
- **Checked:** 2026-12-17

### Fake Coins.ph representatives

Coins.ph says its official representatives do not use personal accounts and will never ask you to pay to a personal account. Official Coins.ph links start with https://coins.ph/ or https://pro.coins.ph/, and its emails come from addresses ending in @coins.ph.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/4540118969625-How-to-spot-fake-Coins-ph-representatives](https://support.coins.ph/hc/en-us/articles/4540118969625-How-to-spot-fake-Coins-ph-representatives)
- **The page says:** “Official representatives do not use personal accounts.” / “Legitimate representatives will never ask you to pay to a personal account.” / “Official Coins.ph URLs should start with "https://coins.ph/" or "https://pro.coins.ph/".” / “Ensure emails come from addresses ending in "@coins.ph".”
- **Checked:** 2026-12-17

### "Guaranteed" returns are a Ponzi sign

Coins.ph warns that Ponzi schemes generally offer high "guaranteed" returns of 20% or more per week or per month, and that all investments carry some risk. Before investing, ask for the BIR registration and SEC secondary license of whoever collects the money; payments to an individual instead of a business account are a red flag.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/900001974003-How-to-spot-an-investment-scheme](https://support.coins.ph/hc/en-us/articles/900001974003-How-to-spot-an-investment-scheme)
- **The page says:** “Ponzi schemes generally offer high "guaranteed" returns of 20% or more per week or per month.” / “All investments carry a certain level of risk” / “ask for their BIR registration and SEC secondary license” / “Payments are made to individuals instead of business accounts”
- **Checked:** 2026-12-17

### Cloud mining contracts need SEC registration

The Securities and Exchange Commission (SEC) has concluded that cloud mining contracts are securities and investment contracts, so firms offering them need proper registration with the SEC. Coins.ph says it does not endorse and is not affiliated with such products.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/360000042901-Are-cloud-mining-contracts-safe](https://support.coins.ph/hc/en-us/articles/360000042901-Are-cloud-mining-contracts-safe)
- **The page says:** “concluding that they are securities and investment contracts” / “firms offering such contracts require proper registration with the SEC” / “Coins.ph does not endorse or is affiliated in any way with such activities or products”
- **Checked:** 2026-12-17

### Where to report a crypto scam

Coins.ph asks scam victims to report through the Coins app or its contact form with screenshots, or by calling its helpline 882-26467 (882-COINS), and says it gives an update within 2 business days. For legal action, report to the PNP Anti-Cybercrime Group or the NBI Cybercrime Division.

- **Official page:** [https://support.coins.ph/hc/en-us/articles/115000045622-Reporting-scam-or-fraudulent-activity](https://support.coins.ph/hc/en-us/articles/115000045622-Reporting-scam-or-fraudulent-activity)
- **The page says:** “Message us immediately through the Coins app or fill out our contact form” / “You can also call us at our helpline: 882-26467 (882-COINS).” / “giving you an update within 2 business days” / “PNP Anti-Cybercrime Group” / “NBI Cybercrime Division”
- **Checked:** 2026-12-17

### Pakistan: every VASP needs a formal licence

All Virtual Asset Service Providers must obtain a formal license before offering services in Pakistan; applications go through the PVARA portal, which covers the Regulatory Sandbox, No Objection Certificates and VASP Licences.

- **Official page:** [https://pvara.gov.pk/](https://pvara.gov.pk/)
- **The page says:** “All Virtual Asset Service Providers must obtain a formal license before offering services in Pakistan.” / “Applications are made through the PVARA application portal, which covers the Regulatory Sandbox, No Objection Certificates and VASP Licences.”
- **Checked:** 2026-12-17

### Pakistan: Virtual Assets Act, 2026 creates PVARA

The Virtual Assets Act, 2026 establishes PVARA as Pakistan's independent federal regulator: a dedicated authority licensing, supervising and regulating Virtual Assets and Virtual Asset Service Providers. The framework was promulgated as an Ordinance in July 2025 and as an Act in March 2026.

- **Official page:** [https://pvara.gov.pk/about](https://pvara.gov.pk/about)
- **The page says:** “In March 2026, the Government of Pakistan introduced a new legal framework to regulate the growing virtual-asset ecosystem. The Virtual Assets Act, 2026 establishes a dedicated authority responsible for licensing, supervising and regulating Virtual Assets (VAs) and Virtual Asset Service Providers (VASPs) operating in the country.” / “Promulgation of Ordinance July 2025 Promulgation of Act March 2026”
- **Checked:** 2026-12-17

### Pakistan: transitional VASPs had until September 5, 2026

Transitional Persons — operating since March 5, 2026 or before — must submit a NOC application by September 5, 2026 or cease operations, as required under Section 70 of the Virtual Assets Act, 2026.

- **Official page:** [https://pvara.gov.pk/](https://pvara.gov.pk/)
- **The page says:** “Transitional Persons — Operating since March 5, 2026 or before, must submit NOC application by September 5, 2026 or cease operations, as required under Section 70 of the Virtual Assets Act, 2026”
- **Checked:** 2026-12-17

### PVARA grievance portal: 2 business days to acknowledge, 30-60 days to investigate

PVARA's complaint portal takes reports of suspected fraud, unlicensed VASPs and service-provider misconduct: initial acknowledgment is sent within 2 business days, full investigation may take 30-60 days, complaints are confidential and get a reference number for tracking.

- **Official page:** [https://pvara.gov.pk/complaints](https://pvara.gov.pk/complaints)
- **The page says:** “Initial acknowledgment is sent within 2 business days. Full investigation may take 30-60 days depending on complexity.” / “Yes, all complaints are treated with strict confidentiality.” / “you will receive a complaint reference number that can be used to track the status of your complaint”
- **Checked:** 2026-12-17

### PVARA: NOCs granted to Binance and HTX

PVARA announced on December 12, 2025 that it granted no objection certificates (NOCs) to major global cryptocurrency exchanges including Binance and HTX.

- **Official page:** [https://pvara.gov.pk/news](https://pvara.gov.pk/news)
- **The page says:** “The Pakistan Virtual Assets Regulatory Authority (PVARA) announced that it has granted no objection certificates (NOCs) to major global cryptocurrency exchanges including Binance and HTX.” / “December 12, 2025”
- **Checked:** 2026-12-17

### FBR: fraudulent emails warning taxpayers

Pakistan's Federal Board of Revenue (FBR) cautions taxpayers on its homepage: beware of fraudulent emails — FBR warns against spammers and scammers.

- **Official page:** [https://www.fbr.gov.pk/](https://www.fbr.gov.pk/)
- **The page says:** “Beware of fraudulent emails - FBR cautions taxpayers against spammers/scammers!”
- **Checked:** 2026-12-17

### PVARA: KYC, monitoring and suspicious-activity reporting (FATF)

PVARA's homepage, under consumer protection: VASPs must verify customer identities (KYC), monitor transactions, maintain records and report suspicious activity, aligning Pakistan with international FATF standards.

- **Official page:** [https://pvara.gov.pk/](https://pvara.gov.pk/)
- **The page says:** “VASPs must verify customer identities (KYC), monitor transactions, maintain records, and report suspicious activity aligning Pakistan with international FATF standards”
- **Checked:** 2026-12-17

### PVARA: penalties, license suspension and legal action

PVARA lists its enforcement powers: authority to impose penalties, suspend licenses and take legal action against non-compliant or unauthorized operators.

- **Official page:** [https://pvara.gov.pk/](https://pvara.gov.pk/)
- **The page says:** “Authority to impose penalties, suspend licenses, and take legal action against non-compliant or unauthorized operators”
- **Checked:** 2026-12-17

### PVARA: licensee operational and security standards

PVARA requires licensees to follow strict operational and security standards: safeguarding customer funds, robust cybersecurity, clear disclosures and transparent business practices.

- **Official page:** [https://pvara.gov.pk/](https://pvara.gov.pk/)
- **The page says:** “Licensees must follow strict operational and security standards safeguarding customer funds, maintaining robust cybersecurity, providing clear disclosures, and ensuring transparent business practices”
- **Checked:** 2026-12-17

### PVARA: two licensing tracks (sandbox and NOC)

PVARA's licensing paths: Track A (Sandbox to Licence) is for firms testing an innovative product under supervision before seeking a Licence; Track B (NOC to Licence) is for firms incorporating a licensed entity in Pakistan.

- **Official page:** [https://pvara.gov.pk/](https://pvara.gov.pk/)
- **The page says:** “Track A Sandbox to Licence For firms testing an innovative product under supervision before seeking a Licence” / “Track B NOC to Licence For firms incorporating a licensed entity in Pakistan”
- **Checked:** 2026-12-17

### PVARA: ECC approves Rs800m grant (September 25, 2025)

PVARA notice dated September 25, 2025: the Economic Coordination Committee (ECC) approves an Rs800 million technical supplementary grant for PVARA to strengthen institutional capacity and develop the regulatory framework for virtual assets.

- **Official page:** [https://pvara.gov.pk/](https://pvara.gov.pk/)
- **The page says:** “ECC Approves Rs800m Grant for Virtual Asset Regulator PVARA The Economic Coordination Committee approves Rs800 million Technical Supplementary Grant for PVARA to strengthen institutional capacity and develop regulatory framework for virtual assets. September 25, 2025”
- **Checked:** 2026-12-17

### FBR: helpline numbers and hours

FBR's homepage lists its helplines: National 051 111 772 772 (Monday to Friday, 08:00 a.m to 11:30 p.m), International 0092 51 111 772 772, and an exclusive line for females 051 9107025 (Monday to Friday, 08:00 a.m to 04:00 p.m).

- **Official page:** [https://www.fbr.gov.pk/](https://www.fbr.gov.pk/)
- **The page says:** “Helpline Monday to Friday: 08:00 a.m to 11:30 p.m National: 051 111 772 772 International: 0092 51 111 772 772 Exclusive Line for Females: 051 9107025 Monday to Friday: 08:00 a.m to 04:00 p.m”
- **Checked:** 2026-12-17

### FBR: AI assistant (Urdu live chat) relaunched

FBR's homepage announces that the FBR AI ASSISTANT — live chat with a chatbot, in Urdu — has been relaunched.

- **Official page:** [https://www.fbr.gov.pk/](https://www.fbr.gov.pk/)
- **The page says:** “"FBR AI ASSISTANT" (LIVE CHAT WITH CHATBOT) has been relaunched”
- **Checked:** 2026-12-17

### FBR: declaration-of-assets platform live for public servants

FBR's homepage: the digital platform for filing of declaration of assets by public servants is live.

- **Official page:** [https://www.fbr.gov.pk/](https://www.fbr.gov.pk/)
- **The page says:** “The digital platform for filing of declaration of assets by public servants is live”
- **Checked:** 2026-12-17

### FBR: new digital invoicing system for PSID

FBR launched a new digital invoicing system for generation/creation of PSID; the iris.fbr.gov.pk/payment link may be used by taxpayers.

- **Official page:** [https://www.fbr.gov.pk/](https://www.fbr.gov.pk/)
- **The page says:** “FBR Launches new Digital Invoicing System For generation/creation of PSID”
- **Checked:** 2026-12-17

### FBR: 236C/236K desk for overseas Pakistanis

FBR offers tax services and guidance for overseas Pakistanis on property transactions under Sections 236C & 236K, with a special facilitation desk.

- **Official page:** [https://www.fbr.gov.pk/](https://www.fbr.gov.pk/)
- **The page says:** “Tax Services & Guidance for Overseas Pakistanis on Property Transactions (Sections 236C & 236K)” / “Special Facilitation Desk for Overseas Pakistanis”
- **Checked:** 2026-12-17

### Pakistan: two VAS regulation sets, notified August 21, 2026

PVARA FAQ: the Authority has made two sets of regulations under section 68 of the Virtual Assets Act, 2026 — the Pakistan Virtual Asset Services Regulations, 2026 and the Pakistan Virtual Asset Services Activity Specific Regulations, 2026 — both notified on August 21, 2026, in force from the date of their gazette notification.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “The Authority has made two sets of regulations under section 68 of the Virtual Assets Act, 2026: the Pakistan Virtual Asset Services Regulations, 2026 (the "Services Regulations") notified on August 21, 2026” / “The Regulations come into force on the date of their gazette notification i.e. on August 21, 2026.”
- **Checked:** 2026-12-18

### Pakistan: a PVARA listing is not an endorsement of the coin

PVARA FAQ: "Does PVARA approve, endorse or guarantee any virtual asset? No." An exchange may list a virtual asset that is not restricted or prohibited and meets the exchange's own published listing standards; a notification made to the Authority in connection with a listing does not constitute approval, and the exchange remains fully responsible for the listing decision. PVARA may still direct a licensee to suspend, restrict or cease activity around a virtual asset.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “Does PVARA approve, endorse or guarantee any virtual asset? No.” / “Any notification made to the Authority in connection with a listing does not constitute approval of the virtual asset, and the Exchange remains fully responsible for its listing decision.” / “The Authority may nevertheless direct a licensee to suspend, restrict or cease a specified activity in relation to a virtual asset where necessary to advance the objectives in section 9(1) of the Act.”
- **Checked:** 2026-12-18

### Pakistan: Schedule I licence categories

PVARA licensing page: the Virtual Assets Act, 2026 sets out the licence categories in Schedule I, and an applicant may apply for one or more — Advisory Services, Broker-Dealer Services, Custody Services, Exchange Services, Lending and Borrowing Services, Virtual Asset Derivatives Services, Management and Investment Services, Transfer and Settlement Services, Asset-Referenced Token Issuance, Fiat-Referenced Token Issuance, and Mining Related Virtual Asset Services. Applicants must be a company registered in Pakistan under the Companies Act 2017, meet minimum paid-up capital per category, and pass fit and proper tests for directors and key personnel.

- **Official page:** [https://pvara.gov.pk/licensing](https://pvara.gov.pk/licensing)
- **The page says:** “The Virtual Assets Act, 2026 sets out the Licence Categories below in Schedule I. An applicant may apply for one or more of them.” / “Advisory Services Advising on virtual assets, including investment advice, portfolio composition and the merits of particular virtual assets. Broker-Dealer Services Receiving and transmitting orders, and dealing in virtual assets on own account or on behalf of clients. Custody Services Safekeeping, holding or controlling virtual assets, or the means of access to them, on behalf of clients. Exchange Services Operating a platform for the exchange of virtual assets for fiat currency or for other virtual assets.” / “Fiat-Referenced Token Issuance Services Issuing tokens that purport to maintain a stable value by reference to a single fiat currency.” / “Legal Entity Registration Applicant must be a company registered in Pakistan under the Companies Act 2017.” / “Minimum Capital Requirements Meet prescribed minimum paid-up capital requirements based on license category.” / “Fit and Proper Test Directors and key personnel must pass fit and proper criteria including background checks.”
- **Checked:** 2026-12-18

### Pakistan: 10-year record keeping, SARs to the FMU

PVARA's legal framework page: licensed VASPs must verify customer identities before onboarding, run real-time transaction monitoring, screen against sanctions lists, maintain records of all transactions and customer information for a minimum of 10 years, and report suspicious transactions or activities to the Financial Monitoring Unit (FMU).

- **Official page:** [https://pvara.gov.pk/regulations](https://pvara.gov.pk/regulations)
- **The page says:** “Record Keeping Maintain comprehensive records of all transactions and customer information for a minimum of 10 years.” / “Suspicious Activity Reporting Report any suspicious transactions or activities to the Financial Monitoring Unit (FMU) immediately.” / “Transaction Monitoring Implement real-time transaction monitoring systems to detect suspicious patterns and unusual activities.”
- **Checked:** 2026-12-18

### Pakistan: announced VAS pilots need PVARA's prior authorization

PVARA Advisory PVARA/ADV/001/2026 (April 26, 2026): any agreement or announced pilot that results in, or directly enables, the provision of Virtual Asset Services requires prior authorization from PVARA; public announcements of MoUs, pilots or stablecoin partnerships without prior engagement with PVARA may give rise to regulatory, reputational and FATF compliance risks, including that the activity may not lawfully proceed. PVARA points to the Regulatory Sandbox, No-Action Relief Letters or the NOC process.

- **Official page:** [https://pvara.gov.pk/advisories/virtual-asset-announcements-and-activities](https://pvara.gov.pk/advisories/virtual-asset-announcements-and-activities)
- **The page says:** “Reference No.: PVARA/ADV/001/2026 Date: April 26, 2026” / “Any agreement or announced pilot that results in, or directly enables, the provision of such services requires prior authorization from PVARA.” / “Public announcements of such initiatives without prior engagement with PVARA may give rise to regulatory, reputational, and FATF compliance risks, including the possibility that the proposed activity may not lawfully proceed.” / “should engage early with PVARA through the Regulatory Sandbox, No-Action Relief Letters, or the No Objection Certificate (NOC) process, and to seek prior authorization.”
- **Checked:** 2026-12-18

### Pakistan: who must hold a PVARA licence

PVARA FAQ: no person may, by way of business, engage in or hold themselves out as engaging in any Virtual Asset Service in or from Pakistan unless they are a company incorporated in Pakistan for that purpose and hold a valid licence from the Authority for the relevant category — and an activity counts as carried on "in or from Pakistan" where it targets, solicits, promotes to, or onboards persons in Pakistan, including through marketing or PKR payment rails.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “No person may, by way of business, engage in or hold themselves out as engaging in any Virtual Asset Service in or from Pakistan unless that person is a company incorporated under the Companies Act, 2017” / “An activity may be regarded as carried on "in or from Pakistan" where it targets, solicits, promotes to, or onboards persons in Pakistan”
- **Checked:** 2026-12-23

### Pakistan: one licence category does not cover another

PVARA FAQ: a licence authorizes only the categories of Virtual Asset Services expressly specified in it; a licensee may not use one category to carry on an activity falling within another, and where a product combines features of more than one category it must obtain licences for all of them.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “A license authorizes only those categories of Virtual Asset Services expressly specified in it.” / “A licensee may not rely on one License Category to carry on an activity falling within another and may not structure or operate its business so as to circumvent the requirements applicable to another category.”
- **Checked:** 2026-12-23

### Pakistan: minimum paid-up capital per licence category

PVARA FAQ: Schedule I of the Services Regulations sets minimum paid-up capital in PKR — Advisory Services 15,000,000; Broker-Dealer Services 75,000,000; Custody Services, Virtual Asset Management and Investment Services, and Virtual Asset Transfer and Settlement Services 200,000,000 each; Fiat-Referenced Token Issuance 300,000,000.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “Schedule I to the Services Regulations sets the minimum paid-up capital as follows (all figures in PKR)” / “Advisory Services 15,000,000 Broker-Dealer Services 75,000,000 Custody Services 200,000,000 Virtual Asset Management and Investment Services 200,000,000 Virtual Asset Transfer and Settlement Services 200,000,000 Fiat-Referenced Token Issuance Services 300,000,000”
- **Checked:** 2026-12-23

### Pakistan: pure mining needs no licence; mining with customer funds does

PVARA FAQ: pure virtual-asset mining by itself is not a licensed activity (section 37(2) of the Act), but mining operations involving customer assets or funds, or otherwise providing services to third parties on a professional basis within the licensed categories, are treated as Virtual Asset Services and require licensing.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “Pure virtual asset mining, by itself, does not constitute a Virtual Asset Service requiring a license, in accordance with section 37(2) of the Act.” / “mining operations involving customer assets or customer funds, or otherwise involving the provision of services to third parties on a professional basis within the categories of Virtual Asset Services, are treated as Virtual Asset Services and require licensing.”
- **Checked:** 2026-12-23

### Pakistan: NOC decision in 60 days, valid 3 months

PVARA FAQ: the Authority decides a complete NOC application within sixty (60) days — grant with conditions or refusal with written reasons; an NOC is valid for three (3) months and may be extended by up to three (3) more months on application made before expiry. An NOC does not authorize operating: it is not a licence and may be withdrawn if obtained on materially false, misleading or incomplete information.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “The Authority within sixty (60) days of receiving a complete application, either grant an NOC subject to conditions, or refuse it with written reasons.” / “An NOC is valid for three (3) months from issuance and may, on application made before expiry and for reasons recorded, be extended for a further period not exceeding three (3) months.” / “An NOC does not constitute a license to carry on any Virtual Asset Service. It is without prejudice to the Authority's full assessment of any subsequent license application and may be withdrawn where it was obtained on the basis of materially false, misleading or incomplete information.”
- **Checked:** 2026-12-23

### Pakistan: licence decision in 90 days, +60 for complex cases

PVARA FAQ: the Authority decides a complete licence application within ninety (90) days, extendable by up to sixty (60) days for reasons recorded in writing where the application is complex, involves novel risks, or requires consultation with other authorities; before refusing, or imposing a materially adverse condition, the applicant must normally get an opportunity to make representations, and a refused NOC application may be re-submitted once the grounds are addressed.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “The Authority will decide a complete application within ninety (90) days.” / “That period may be extended by up to sixty (60) days, for reasons recorded in writing, where the application is complex, involves novel risks, or requires consultation with other competent authorities.” / “Before refusing an application, or imposing any materially adverse condition or limitation, it must give the applicant an opportunity to make representations” / “Where an NOC application is refused, a fresh application may be submitted once the grounds for refusal have been addressed”
- **Checked:** 2026-12-23

### Pakistan: at least 3 directors, 1/3 independent, prior approval for CEO

PVARA FAQ: a licensee must appoint at least 3 directors; the board must include Independent Directors comprising at least one third (1/3) of the board (unless the Authority specifies otherwise); a proposed director or managing director may not take charge until the Authority approves the appointment, while other Key Individuals do not need prior approval but the VASP must satisfy fit-and-proper requirements for them.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “A licensee must appoint at least 3 directors.” / “must comprise at least one third (1/3) of the Board” / “A proposed director or managing director may not assume charge of office until their appointment has been approved by the Authority” / “The appointment of Key Individuals other than the Managing Director and directors does not require the Authority's approval”
- **Checked:** 2026-12-23

### Pakistan: start-up deadline and one-year dormancy

PVARA FAQ: the Authority may require a licensee to commence business within a period stated in the licence; if it does not, the licensee must promptly notify the Authority, which may vary, suspend or revoke the licence unless an extension is granted for reasons recorded in writing. Ceasing to carry on the licensed Virtual Asset Service for a continuous period of one year (or such other period as the Authority specifies) is a ground for suspension or revocation.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “The Authority may require a licensee to commence business within a period stated in the licence.” / “ceasing to carry on the licensed Virtual Asset Service for a continuous period of one year”
- **Checked:** 2026-12-23

### PVARA: public register of licensees

PVARA FAQ: the Authority maintains and publishes an up-to-date public register of licensees; separately, every licensee must publish on its own website its legal name, registered office address in Pakistan, contact details, its license number, and the License Categories and Virtual Asset Services for which it is authorized.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “The Authority maintains and publishes an up-to-date public register of licensees in accordance with the Act.” / “every licensee must publish on its own website its legal name, registered office address in Pakistan, contact details, its license number, and the License Categories and Virtual Asset Services for which it is authorized.”
- **Checked:** 2026-12-24

### PVARA: 100% foreign ownership allowed

PVARA FAQ: yes — a company with 100% foreign shareholding may be incorporated to provide Virtual Asset Services; the Virtual Assets Act, 2026 and the Regulations do not require any Pakistani shareholding or cap foreign ownership, but the applicant must be incorporated in Pakistan under the Companies Act, 2017 and have at least three directors.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “Can a company with 100% foreign shareholding for the purposes of providing Virtual Asset Services be incorporated.” / “The Virtual Assets Act, 2026 and the Regulations do not require any Pakistani shareholding or cap foreign ownership.” / “The applicant must be incorporated in Pakistan under the Companies Act, 2017 and have at least three directors.”
- **Checked:** 2026-12-24

### PVARA: refusal reasons, representations, appeals

PVARA FAQ: the Authority must provide written reasons for a refusal; before refusing an application, or imposing any materially adverse condition or limitation, it must give the applicant an opportunity to make representations (except in urgent cases). Where an NOC application is refused, a fresh application may be submitted once the grounds have been addressed, or reconsideration requested. Any person aggrieved by an order or decision may appeal under Chapter 11 of the Act.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “The Authority must provide written reasons.” / “Before refusing an application, or imposing any materially adverse condition or limitation, it must give the applicant an opportunity to make representations, except in urgent cases, where the opportunity to be heard must be given as soon as reasonably practicable afterwards.” / “Any person aggrieved by an order or decision under the Regulations may appeal in accordance with Chapter 11 of the Act and the prescribed Rules.”
- **Checked:** 2026-12-24

### PVARA: director approval within 30 Business Days

PVARA FAQ: the Authority must notify the licensee of its decision on a director / Controller approval within thirty (30) Business Days of receiving a complete application; if it cannot decide in time because information is awaited, it must notify the reason for delay and the revised expected decision date, and provide an updated status at least every fifteen (15) Business Days until determination.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “The Authority must notify the licensee of its decision within thirty (30) Business Days of receiving a complete application.” / “identify the outstanding matter, notify the reason for delay and the revised expected decision date, and provide an updated status at least every fifteen (15) Business Days until determination.”
- **Checked:** 2026-12-24

### PVARA: sandbox finisher skips NOC

PVARA FAQ: a sandbox participant that successfully completes its testing may apply directly for a licence under Regulation 7 and is not required to obtain a separate NOC; participation in a sandbox does not create an entitlement to a licence.

- **Official page:** [https://pvara.gov.pk/faq](https://pvara.gov.pk/faq)
- **The page says:** “Where a sandbox participant successfully completes its testing to the satisfaction of the Authority, it may apply directly for a licence under Regulation 7 and is not required to obtain a separate NOC.” / “Participation in a sandbox does not, however, create an entitlement to a licence”
- **Checked:** 2026-12-24

درستیاں اور اپڈیٹس:[چینل جوائن کریں](https://t.me/+5qmNxm6jKDk5Y2Y1)
