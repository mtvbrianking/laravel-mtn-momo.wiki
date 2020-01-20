# Prerequisites

First, submit you KYC forms to MTN [here](https://momodeveloper.mtn.com/go-live)

![MTN MOMO Go Live KYC](https://i.imgur.com/sKBwLBM.png)

# Client Application.

In production, client application credentials are managed through the [partner portal](https://mobilemoneyreadonly.mtn.co.ug/partner).

![MTN MOMO Partner Portal](https://imgur.com/8xx1MHG.png)

**Client APP ID**

Also called; `API User ID`, `appUser`, `X-Reference-Id`

```bash
MOMO_COLLECTION_ID="..."
```

**Client APP Secret**

Also called; `apiKey`

```bash
MOMO_COLLECTION_SECRET="..."
```

**Product Key**

Also called; `Subscription Key`

```bash
MOMO_COLLECTION_SUBSCRIPTION_KEY="..."
```

**Callback URI**

Also called; `providerCallbackHost`

```bash
MOMO_COLLECTION_REDIRECT_URI="..."
```

**Environment**

Also called; `targetEnvironment`

```bash
MOMO_ENVIRONMENT="..."
```

**Base URI**

```bash
MOMO_API_BASE_URI="..."
```

**Currency**

```bash
MOMO_CURRENCY="..."
```

## Note:

**MSISDN**

Format: Country code without `+`

# Documentation

[Live Env Docs](https://momoapi.mtn.com/api-documentation)

![MTN MOMO API Documentation - Live](https://imgur.com/i29kxYL.png)

[Sandbox Env Docs](https://momodeveloper.mtn.com/api-documentation)

![MTN MOMO API Documentation - Sandbox](https://imgur.com/9MVk0ft.png)