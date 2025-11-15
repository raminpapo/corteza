# 1500_record_settings.yaml

## File Metadata
- **Path**: `server/provision/700_crm/1500_record_settings.yaml`
- **Size**: 749 bytes
- **Language**: yaml
- **Lines**: 27

## Source Code

```yaml
namespace: crm
records:
  Settings:
  - (envoy): { skipIf: "!missing" }
    values:
      QuoteExpirationDays: "30"
      QuoteNextNumber: "1"
      OpportunityCloseDateDays: "30"
      OpportunityProbability: "10"
      OpportunityForecaseCategory: "Pipeline"
      OpportunityStagename: "Qualification"
      ContractNextNumber: "1"
      ContractDefaultTime: "12"
      CaseNextNumber: "1"
      SolutionNextNumber: "1"
      ScoreBudget: "1"
      ScoreAuthority: "1"
      ScoreNeed: "1"
      ScoreTimescale: "1"
      ScoreTurnover: "0"
      ScoreYearsInBusiness: "1"
      ScoreSource: "0"
      ScoreProductKnowlege: "0"
      ScoreTechnicalDepth: "0"
      ScoreCompetition: "1"
      ScoreCriticality: "1"
      ScoreRepeatPurchase: "1"

```



## Overview

This is a yaml file.

This file contains 27 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

