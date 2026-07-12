# IT Security Policy

**Owner:** [[michael-torres]]
**Last reviewed:** 2026-01-15
**Next review:** 2026-07-15

## Key Policies

### Access Control
- All systems require MFA (hardware key preferred)
- VPN required for remote access
- Quarterly access reviews by [[james-morrison]]
- Principle of least privilege enforced

### Data Classification
- **Critical:** Private keys, client PII, trading algorithms
- **Confidential:** Portfolio positions, LP information, financial reports
- **Internal:** Meeting notes, research memos, operational data
- **Public:** Marketing materials, job postings

### Incident Response
1. Detect → [[michael-torres]] notified within 15 minutes
2. Contain → isolate affected systems
3. Investigate → root cause analysis
4. Remediate → fix + post-mortem
5. Report → [[james-morrison]] for regulatory notification if required

### Crypto-Specific Security
- Cold wallet keys: 2-of-3 multisig, hardware security modules (HSM)
- Key ceremony: requires [[alex-chen]] + [[james-morrison]] + [[michael-torres]]
- Hot wallet limits: <$500K per address
- See [[compliance-crypto-guidelines]] for custody requirements
