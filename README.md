# Bank Cloud Landing-Zone Checklist

Azure and AWS landing-zone checklists for regulated financial institutions — the controls examiners expect to find, and the evidence each produces.

## Azure landing zone

- [ ] Management-group hierarchy separating platform vs banking workloads
- [ ] Azure Policy initiative mapped to bank control framework
- [ ] Private endpoints on all data stores; no public IPs
- [ ] Centralised Log Analytics with retention aligned to record-keeping duties
- [ ] Conditional Access + PIM — no standing admin
- [ ] Documented exit/portability position

## AWS landing zone

- [ ] AWS Organizations: production / non-prod / security-logging / sandbox accounts
- [ ] SCPs as enforcement layer (deny public S3, restrict regions, require encryption)
- [ ] CloudTrail every account, every region -> locked-down log archive
- [ ] GuardDuty enabled org-wide, findings triaged
- [ ] No long-lived access keys in code; roles over users
- [ ] KMS key control documented — ownership, rotation, usage boundaries

## Exam questions both must answer

1. Show the inventory of accounts/subscriptions and owners
2. Who can access production — and when was it last reviewed?
3. How is configuration compliance continuously verified?
4. What happens if the provider fails? (concentration risk)
5. How do you exit? (portability evidence)

Maintained by [GP Tech](https://us.gp-tech.co.uk) — Azure: https://us.gp-tech.co.uk/services/azure-cloud-consulting/ · AWS: https://us.gp-tech.co.uk/services/aws-cloud-consulting/ — UK/EU: https://www.gp-tech.co.uk/services/cloud-transformation/
