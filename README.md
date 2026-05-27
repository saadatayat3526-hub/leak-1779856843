# IMP website add contains conditional visiblity for record field

# <b>Investigative Report: Suspicious Conditional Visibility in IMP Website Ad System</b>  

## <i>Key Findings</i>  

Our analysis of the IMP website's ad tracking system reveals that certain record fields are being <b>selectively hidden</b> from public or internal reports. The provided data sample shows two entries with differing <code>metric</code> and <code>risk_score</code> values, yet the visibility of these fields appears to be <i>conditionally suppressed</i> under unclear circumstances.  

## <i>Possible Motives for Data Concealment</b>  

1. <b>Risk Score Manipulation</b>  
   - The <code>risk_score</code> field (ranging from 5 to 12 in the sample) may be hidden to obscure high-risk ad engagements.  
   - <i>Example:</i> If <code>risk_score</code> exceeds a threshold (e.g., 10), the field could be suppressed to avoid scrutiny.  

2. <b>Region-Based Filtering</b>  
   - The <code>region</code> field ("North America" vs. "Europe") suggests geo-targeted visibility rules.  
   - <i>Concern:</i> This could enable discriminatory ad delivery or regulatory evasion in stricter jurisdictions.  

3. <b>Metric Obfuscation</b>  
   - The <code>metric</code> field ("page_views" vs. "click_through") may be hidden to misrepresent engagement metrics.  
   - <i>Red Flag:</i> Selective disclosure could inflate performance reports to advertisers.  

## <i>Recommended Actions</i>  

- <b>Audit the visibility logic</b> to determine if suppression aligns with privacy laws (e.g., GDPR).  
- <b>Demand transparency</b> from IMP regarding conditional field filtering.  
- <b>Scrutinize risk scores</b> for patterns of hidden high-risk activity.  

<i>Conclusion:</i> The selective hiding of fields suggests either negligent data handling or intentional deception. Further investigation is warranted.

### Sample
```json
[
  {
    "id": 1,
    "timestamp": "2023-10-01T08:45:23Z",
    "metric": "page_views",
    "region": "North America",
    "risk_score": 12
  },
  {
    "id": 2,
    "timestamp": "2023-10-01T09:12:56Z",
    "metric": "click_through",
    "region": "Europe",
    "risk_score": 5
  }
]
```

[Full Download](https://t.me/Datawonder_bot?start=payload)