# Free Email Sending Tools

## Mailgun

**Free Tier Limits:**
- 5,000 emails/month forever
- 300 emails/day on sandbox
- API-based sending

**How to Set Up:**
1. Sign up at [mailgun.com](https://www.mailgun.com)
2. Verify your sandbox domain (or add own domain)
3. Send emails via API:
```python
import requests
response = requests.post(
    "https://api.mailgun.net/v3/YOUR_DOMAIN/messages",
    auth=("api", "YOUR_API_KEY"),
    data={"from": "Excited User <you@YOUR_DOMAIN>",
          "to": "recipient@example.com",
          "subject": "Hello",
          "text": "Testing some Mailgun awesomness!"}
)
```

**Alternatives:** SendGrid, Mailjet

---

## SendGrid (Twilio)

**Free Tier Limits:**
- 100 free emails/day
- 5,000 contacts max
- Marketing & transactional

**How to Set Up:**
1. Sign up at [sendgrid.com](https://sendgrid.com)
2. Create API key in settings
3. Send email:
```python
import requests
response = requests.post(
    "https://api.sendgrid.com/v3/mail/send",
    headers={"Authorization": "Bearer YOUR_API_KEY"},
    json={"personalizations": [{"to": [{"email": "user@example.com"}]}],
          "from": {"email": "you@verified.com"},
          "subject": "Hello",
          "content": [{"type": "text/plain", "value": "Hello!"}]}
)
```

**Alternatives:** Mailgun, AWS SES

---

## Mailjet

**Free Tier Limits:**
- 25,000 free emails/month
- 5 emails per second
- No credit card required

**How to Set Up:**
1. Sign up at [mailjet.com](https://www.mailjet.com)
2. Get API Key and Secret
3. Send:
```python
import mailjet
mj = mailjet.Client(auth=("YOUR_API_KEY", "YOUR_SECRET"))
data = {
    "FromEmail": "you@example.com",
    "Recipients": [{"Email": "recipient@example.com"}],
    "Subject": "Hello",
    "TextPart": "Message body"
}
result = mj.send(data)
```

**Alternatives:** SendGrid, Postmark

---

## AhaSend

**Free Tier Limits:**
- Completely free transactional email
- Fast delivery
- Built-in tracking

**How to Set Up:**
1. Sign up at [ahasend.com](https://ahasend.com)
2. Create API key
3. Send:
```python
import requests
response = requests.post(
    "https://api.ahasend.com/v1/send",
    json={"to": "user@example.com", "subject": "Hi", "body": "Hello!"},
    headers={"Authorization": "Bearer YOUR_KEY"}
)
```

**Alternatives:** Resend, Postmark

---

## Gmail API (Free for Personal)

**Free Tier Limits:**
- 500 recipients/day (free Gmail)
- 2,000 recipients/day (Google Workspace)
- Requires OAuth setup

**How to Set Up:**
1. Go to Google Cloud Console
2. Enable Gmail API
3. Create OAuth credentials
4. Use Google client libraries

**Alternatives:** Microsoft Graph (Outlook), Amazon SES

---

## Nodemailer (Library + Free SMTP)

**Free with Gmail/SMTP:**
```javascript
const nodemailer = require('nodemailer');
const transporter = nodemailer.createTransport({
    service: 'gmail',
    auth: { user: 'you@gmail.com', pass: 'app-password' }
});
transporter.sendMail({ from: 'you@gmail.com', to: 'user@test.com', subject: 'Hi', text: 'Hello' });
```

**Free SMTP Servers:**
- [Ethereal.email](https://ethereal.email) - Test emails
- [Mailtrap](https://mailtrap.io) - Dev testing
- [SendMail](https://www.sendmail.com) - Self-hosted

**Alternatives:** AWS SES (free tier), Mailgun
