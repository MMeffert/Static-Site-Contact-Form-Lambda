# Static Site Contact Form Lambda

A serverless contact form backend for static websites. A visitor's browser posts the form to an API Gateway endpoint; a Lambda function validates it, checks a bot-protection proof (Google reCAPTCHA Enterprise by default, or ALTCHA), and sends the message by email through AWS SES. It was built for Roundhouse Partners Inc. sites and is published for anyone to reuse (MIT license).

Status: active. It is a template, not a single running service: each site that uses it deploys its own Lambda, API Gateway and secrets in its own AWS account (region `us-east-1`).

## How it works

```
Browser form --POST /contact--> API Gateway --> Lambda (lambda/contact-form.ts)
                                                  |-- Secrets Manager (reCAPTCHA or ALTCHA keys)
                                                  |-- reCAPTCHA Enterprise API, or ALTCHA proof check + DynamoDB replay table
                                                  '-- SES SendEmail --> your inbox
Browser (ALTCHA only) --GET /contact/challenge--> same Lambda
```

- Backend: TypeScript compiled with `tsc` (target ES2020, strict) and run on the Lambda `nodejs22.x` runtime. AWS SDK v3 clients for SES, Secrets Manager and DynamoDB; `altcha-lib` for ALTCHA. Versions: `lambda/package.json`.
- Frontend: vanilla JavaScript plus jQuery.

Files:

- `lambda/contact-form.ts`: the Lambda handler (validation, sanitizing, CORS, CAPTCHA check, SES send).
- `lambda/package.json`, `lambda/package-lock.json`, `lambda/tsconfig.json`: build and dependencies.
- `lambda/tests/contact-form.test.cjs`, `lambda/tests/frontend.test.cjs`: backend and frontend tests.
- `website/js/contact-form.js`, `website/js/recaptcha-loader.js`: browser scripts for submitting the form and loading reCAPTCHA.
- `website/contact-form-example.html`: example form using reCAPTCHA.
- `website/contact-form-altcha-example.html`: example form using ALTCHA.
- `index.js`: old example code kept for reference only. Do not deploy it.
- `SECURITY.md`: security policy. `CLAUDE.md`: notes for AI coding agents.

## Setup (local)

Prerequisites: Node.js and npm. For a real deployment you also need an AWS account with the AWS CLI configured, a domain for SES verification, and a Google Cloud account if you use reCAPTCHA Enterprise.

```bash
cd lambda
npm ci
npm run build   # tsc: writes contact-form.js next to the .ts file
```

There is no local server; the handler runs only in Lambda. To stand up the AWS side, follow the step-by-step sections below (reCAPTCHA, SES, Lambda, API Gateway, ALTCHA, frontend).

## Config and secrets

The Lambda reads these environment variables:

| Variable | Used when | Meaning |
| --- | --- | --- |
| `FROM_EMAIL` | always | SES-verified sender address |
| `TO_EMAIL` | always | Address that receives submissions |
| `CAPTCHA_PROVIDER` | optional | `altcha` or `recaptcha`; unset means `recaptcha`; any other value makes every submission fail with a 500 |
| `RECAPTCHA_SECRET_ARN` | reCAPTCHA | ARN of a Secrets Manager secret holding JSON `{"apiKey","projectId","siteKey"}` |
| `ALTCHA_SECRET_ARN` | ALTCHA | ARN of a Secrets Manager secret holding JSON `{"hmacKey"}` |
| `ALTCHA_CHALLENGE_TABLE` | ALTCHA | DynamoDB table name for replay protection |

Secret values live only in AWS Secrets Manager (example name `your-site/recaptcha`); never commit them. The region is hard-coded to `us-east-1`. The CORS origin allowlist is hard-coded in `lambda/contact-form.ts` (`allowedOrigins`, placeholder `https://yourdomain.com`): edit it for your site. The browser script `website/js/contact-form.js` has a `site` value and the example HTML has API URL and site-key placeholders to replace.

## Tests and CI

```bash
cd lambda
npm ci
npm test   # runs tsc, then node --test tests/*.test.cjs
```

AWS and reCAPTCHA calls are mocked, so tests send no email and need no credentials. There are no CI workflows in this repo (no `.github/`); run the tests before merging.

## Deploy

No automated deploy. Build, zip `contact-form.js`, `package.json` and `node_modules/`, and create or update the Lambda by hand as shown in "Instructions for Lambda Setup" below. There is no DEPLOY.md.

## Gotchas and history

- 2026-11 (PR #2): optional ALTCHA support added. Only the widget 2.x / v1 proof format is accepted; widget 3.x / v2 proofs are not.
- `.gitignore` ignores `*.js` except `website/js/*.js`, so compiled output is never committed (`index.js` is tracked from before this rule).
- The sender and recipient, region and allowed origins are not read from config files; changing them means editing code or Lambda environment variables as listed above.
- Subjects must be strings of at most 200 characters with no control characters; they are rejected before any CAPTCHA or email step.
- Do not switch only half of the system between providers: the frontend example and `CAPTCHA_PROVIDER` must match.

## Where to read more

- `SECURITY.md` for the security policy.
- The sections below for AWS and frontend setup details, API testing, troubleshooting and cost.

## Instructions for reCAPTCHA Setup

reCAPTCHA remains the default when `CAPTCHA_PROVIDER` is unset. To use ALTCHA instead,
follow the ALTCHA setup below and set `CAPTCHA_PROVIDER=altcha`.

## ALTCHA Setup (Optional)

The Lambda supports ALTCHA widget **2.x**, using its v1 SHA-256 proof format. It
generates challenges at `GET /contact/challenge` and verifies the base64 `altcha`
field on `POST /contact`. Challenges expire after five minutes. Verification uses
the upstream `altcha-lib/v1` API, including HMAC validation; no client-supplied
verification flag is trusted.

1. Store a cryptographically random signing key in Secrets Manager as JSON:
   `{"hmacKey":"YOUR_RANDOM_SIGNING_KEY"}`. Keep this key on the server.
2. Create a DynamoDB table in `us-east-1` with a String partition key named
   `challenge`. Enable TTL on its Number attribute `expires`. The Lambda uses an
   atomic conditional put to reject reused proofs across concurrent invocations;
   TTL removes expired records later. Choose on-demand capacity for low traffic.
3. Give the Lambda role `secretsmanager:GetSecretValue` on that secret and
   `dynamodb:PutItem` on that table, in addition to the existing SES permissions.
4. Configure the Lambda environment:

   | Variable | Value |
   | --- | --- |
   | `CAPTCHA_PROVIDER` | `altcha` |
   | `ALTCHA_SECRET_ARN` | ARN of the signing-key secret |
   | `ALTCHA_CHALLENGE_TABLE` | Name of the DynamoDB table |
   | `FROM_EMAIL`, `TO_EMAIL` | Existing SES email configuration |

5. Add `GET /contact/challenge` and its `OPTIONS` method to API Gateway using the
   same Lambda proxy integration and invoke permission as `POST /contact`.
   Deploy the API stage. Disable caching on the challenge route; responses also
   carry `Cache-Control: no-store`. Keep the existing origin allowlist configured
   for your website.
6. Use `website/contact-form-altcha-example.html`, replacing `YOUR_API_GATEWAY_URL`
   with the submission URL and `YOUR_ALTCHA_CHALLENGE_URL` with the challenge URL
   from step 5. The example pins ALTCHA widget 2.3.0. Self-host the same widget
   distribution if your site's content security policy restricts CDN scripts.

Missing or invalid proofs, expired or replayed challenges, and secret/table failures
prevent email delivery. ALTCHA mode never falls back after failed verification. To
switch back during rollout, change both the Lambda provider to `recaptcha` (or unset
it) and the frontend to `website/contact-form-example.html`, retaining the original
`RECAPTCHA_SECRET_ARN` configuration. ALTCHA widget 3.x/v2 proofs and Sentinel server
signatures are not accepted by this v1 integration.

### Build and Test

From `lambda/`, run `npm ci` followed by `npm test`. Tests cover valid, tampered,
expired, missing, and replayed proofs, concurrent reuse, storage failure, the
challenge round trip, legacy reCAPTCHA behavior, and frontend submission handling.
AWS and reCAPTCHA calls are mocked; tests do not send email or deploy resources.

Email subjects must be strings of at most 200 characters without control
characters (including carriage returns, line feeds, and null bytes). Invalid
subjects are rejected before CAPTCHA verification or email delivery.

## reCAPTCHA Configuration

### 1. Create a Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Enable the reCAPTCHA Enterprise API

### 2. Create a reCAPTCHA Site Key

1. Navigate to **Security** > **reCAPTCHA Enterprise**
2. Click **Create Key**
3. Configure:
   - **Display name**: Your website name
   - **Platform type**: Website
   - **Domains**: Add your domain (e.g., `yourdomain.com`)
   - **reCAPTCHA type**: Score-based (recommended)
4. Save the **Site Key** - you'll need this for your website

### 3. Create an API Key

1. Go to **APIs & Services** > **Credentials**
2. Click **Create Credentials** > **API Key**
3. Restrict the API key to reCAPTCHA Enterprise API only
4. Save the **API Key** - you'll need this for AWS Secrets Manager

### 4. Get Your Project ID

1. In Google Cloud Console, note your **Project ID** (shown at the top)
2. You'll need this for AWS Secrets Manager

## Instructions for SES Setup

### 1. Verify Your Email Address

```bash
aws ses verify-email-identity --email-address info@yourdomain.com --region us-east-1
```

Check your email and click the verification link.

### 2. Request Production Access (Optional)

By default, SES is in sandbox mode and can only send to verified addresses. For production:

1. Go to AWS SES Console
2. Click **Account Dashboard**
3. Click **Request production access**
4. Fill out the form explaining your use case

### 3. Verify Your Domain (Recommended)

For better deliverability:

1. Go to SES Console > **Verified identities**
2. Click **Create identity** > **Domain**
3. Enter your domain name
4. Add the provided DNS records to your domain

## Instructions for Lambda Setup

### 1. Install Dependencies

```bash
cd lambda
npm install
```

### 2. Compile TypeScript

```bash
npx tsc
```

### 3. Create AWS Secrets Manager Secret

Store your reCAPTCHA credentials securely:

```bash
aws secretsmanager create-secret \
  --name your-site/recaptcha \
  --description "reCAPTCHA Enterprise credentials" \
  --secret-string '{"apiKey":"YOUR_API_KEY","projectId":"YOUR_PROJECT_ID","siteKey":"YOUR_SITE_KEY"}' \
  --region us-east-1
```

Note the ARN returned - you'll need it for the Lambda environment variable.

### 4. Create IAM Role for Lambda

Create a file `trust-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Create the role:

```bash
aws iam create-role \
  --role-name ContactFormLambdaRole \
  --assume-role-policy-document file://trust-policy.json
```

Attach policies:

```bash
# Basic Lambda execution
aws iam attach-role-policy \
  --role-name ContactFormLambdaRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

# SES send email
aws iam put-role-policy \
  --role-name ContactFormLambdaRole \
  --policy-name SESSendEmail \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Action": ["ses:SendEmail", "ses:SendRawEmail"],
        "Resource": "*"
      }
    ]
  }'

# Secrets Manager read
aws iam put-role-policy \
  --role-name ContactFormLambdaRole \
  --policy-name SecretsManagerRead \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Action": "secretsmanager:GetSecretValue",
        "Resource": "arn:aws:secretsmanager:us-east-1:YOUR_ACCOUNT_ID:secret:your-site/recaptcha-*"
      }
    ]
  }'
```

### 5. Create Lambda Function

```bash
cd lambda
zip -r function.zip contact-form.js package.json node_modules/

aws lambda create-function \
  --function-name ContactFormFunction \
  --runtime nodejs22.x \
  --role arn:aws:iam::YOUR_ACCOUNT_ID:role/ContactFormLambdaRole \
  --handler contact-form.handler \
  --zip-file fileb://function.zip \
  --timeout 10 \
  --environment Variables="{FROM_EMAIL=info@yourdomain.com,TO_EMAIL=info@yourdomain.com,RECAPTCHA_SECRET_ARN=arn:aws:secretsmanager:us-east-1:YOUR_ACCOUNT_ID:secret:your-site/recaptcha-XXXXXX}" \
  --region us-east-1
```

## Instructions for API Gateway Setup

### 1. Create REST API

```bash
API_ID=$(aws apigateway create-rest-api \
  --name "Contact Form API" \
  --description "API for contact form submissions" \
  --region us-east-1 \
  --query 'id' \
  --output text)

echo "API ID: $API_ID"
```

### 2. Get Root Resource ID

```bash
ROOT_ID=$(aws apigateway get-resources \
  --rest-api-id $API_ID \
  --region us-east-1 \
  --query 'items[0].id' \
  --output text)
```

### 3. Create /contact Resource

```bash
RESOURCE_ID=$(aws apigateway create-resource \
  --rest-api-id $API_ID \
  --parent-id $ROOT_ID \
  --path-part contact \
  --region us-east-1 \
  --query 'id' \
  --output text)
```

### 4. Create POST Method

```bash
aws apigateway put-method \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method POST \
  --authorization-type NONE \
  --region us-east-1
```

### 5. Integrate with Lambda

```bash
LAMBDA_ARN="arn:aws:lambda:us-east-1:YOUR_ACCOUNT_ID:function:ContactFormFunction"

aws apigateway put-integration \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method POST \
  --type AWS_PROXY \
  --integration-http-method POST \
  --uri "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/$LAMBDA_ARN/invocations" \
  --region us-east-1
```

### 6. Grant API Gateway Permission to Invoke Lambda

```bash
aws lambda add-permission \
  --function-name ContactFormFunction \
  --statement-id apigateway-invoke \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:us-east-1:YOUR_ACCOUNT_ID:$API_ID/*/*" \
  --region us-east-1
```

### 7. Enable CORS

```bash
aws apigateway put-method \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method OPTIONS \
  --authorization-type NONE \
  --region us-east-1

aws apigateway put-integration \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method OPTIONS \
  --type MOCK \
  --request-templates '{"application/json":"{\"statusCode\": 200}"}' \
  --region us-east-1

aws apigateway put-method-response \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method OPTIONS \
  --status-code 200 \
  --response-parameters '{"method.response.header.Access-Control-Allow-Headers":false,"method.response.header.Access-Control-Allow-Methods":false,"method.response.header.Access-Control-Allow-Origin":false}' \
  --region us-east-1

aws apigateway put-integration-response \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method OPTIONS \
  --status-code 200 \
  --response-parameters '{"method.response.header.Access-Control-Allow-Headers":"'\''Content-Type,X-Amz-Date,Authorization,X-Api-Key'\''',"method.response.header.Access-Control-Allow-Methods":"'\''POST,OPTIONS'\''',"method.response.header.Access-Control-Allow-Origin":"'\''https://yourdomain.com'\'''"}' \
  --region us-east-1
```

### 8. Deploy API

```bash
aws apigateway create-deployment \
  --rest-api-id $API_ID \
  --stage-name prod \
  --region us-east-1

echo "API URL: https://$API_ID.execute-api.us-east-1.amazonaws.com/prod/contact"
```

## Instructions for Website Setup

### 1. Update Lambda Function

Edit `lambda/contact-form.ts` and update:

```typescript
const allowedOrigins = ['https://yourdomain.com', 'https://www.yourdomain.com'];
```

### 2. Add Meta Tags to Your HTML

In your HTML `<head>` section:

```html
<!-- Configure your API endpoint and reCAPTCHA site key -->
<meta name="contact-api" content="https://YOUR_API_ID.execute-api.us-east-1.amazonaws.com/prod/contact">
<meta name="recaptcha-site-key" content="YOUR_RECAPTCHA_SITE_KEY">

<!-- Load reCAPTCHA -->
<script src="js/recaptcha-loader.js"></script>
```

### 3. Add the Contact Form HTML

```html
<form id="contact-form" method="post" role="form" aria-describedby="message">
    <p id="message" role="status" aria-live="polite" aria-atomic="true" tabindex="-1"></p>
    
    <div>
        <label for="name">Name *</label>
        <input type="text" id="name" name="name" required aria-required="true">
    </div>
    
    <div>
        <label for="mail">Email *</label>
        <input type="email" id="mail" name="mail" required aria-required="true">
    </div>
    
    <div>
        <label for="subject">Subject</label>
        <input type="text" id="subject" name="subject">
    </div>
    
    <div>
        <label for="comment">Message *</label>
        <textarea id="comment" name="comment" rows="5" required aria-required="true"></textarea>
    </div>
    
    <button type="button" id="contact-submit" aria-label="Send message">
        Send Message
    </button>
</form>
```

### 4. Include JavaScript Files

Before closing `</body>` tag:

```html
<!-- jQuery (required) -->
<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
<script src="js/contact-form.js"></script>
```

### 5. Update contact-form.js

Edit `website/js/contact-form.js` and update the `site` field:

```javascript
var data = {
  site: 'yourdomain.com',  // Update this
  name: name,
  email: email,
  subject: subject,
  message: message,
  recaptchaToken: token
};
```

## Testing

### Test the Lambda Function Directly

```bash
aws lambda invoke \
  --function-name ContactFormFunction \
  --payload '{"body":"{\"name\":\"Test User\",\"email\":\"test@example.com\",\"subject\":\"Test\",\"message\":\"Test message\",\"recaptchaToken\":\"test\"}"}' \
  --region us-east-1 \
  response.json

cat response.json
```

### Test via API Gateway

```bash
curl -X POST https://YOUR_API_ID.execute-api.us-east-1.amazonaws.com/prod/contact \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "test@example.com",
    "subject": "Test Subject",
    "message": "This is a test message",
    "recaptchaToken": "test_token"
  }'
```

## Security Features

- **Input Validation**: Name, email, and message length validation
- **Email Sanitization**: HTML entity encoding to prevent injection
- **CORS Protection**: Only allows requests from specified domains
- **reCAPTCHA Enterprise**: Bot protection with score-based verification
- **Rate Limiting**: Can be configured in API Gateway
- **Secrets Management**: reCAPTCHA credentials stored in AWS Secrets Manager

## Troubleshooting

### Email Not Sending

1. Check SES email verification status
2. Verify Lambda has SES permissions
3. Check CloudWatch Logs for errors

### CORS Errors

1. Verify allowed origins in Lambda function
2. Check API Gateway CORS configuration
3. Ensure OPTIONS method is configured

### reCAPTCHA Failing

1. Verify site key matches your domain
2. Check API key has correct permissions
3. Review CloudWatch Logs for reCAPTCHA errors

### Lambda Timeout

1. Increase timeout in Lambda configuration
2. Check network connectivity to Google reCAPTCHA API

## Cost Estimate

For a typical small website (100 submissions/month):

- **Lambda**: Free tier covers 1M requests/month
- **API Gateway**: Free tier covers 1M requests/month
- **SES**: $0.10 per 1,000 emails = $0.01/month
- **Secrets Manager**: $0.40/month per secret

**Total**: ~$0.41/month

## License

MIT License - Feel free to use this for your own projects!

## Credits

Based on the contact form implementation used by [Roundhouse Partners Inc.](https://roundhousepartnersinc.com)
