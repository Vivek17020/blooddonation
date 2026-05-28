EmailService.java — the core async email engine with 6 notification types:

Trigger	Email Sent To	Template
New user registers	New user	Welcome + account details
Razorpay payment verified	Payer	Donation receipt with payment ID
Appointment booked	Donor	Confirmed date, time, prep tips
Appointment cancelled	Donor	Cancellation notice + rebook link
Blood request approved	Requester	Approval details + collection info
Blood request rejected	Requester	Rejection reason + resubmit link
All emails are sent asynchronously — they never slow down the API response. If SMTP isn't configured, emails log a warning and are silently skipped.

Branded HTML email templates — all emails share a consistent layout: red gradient header, info table cards, coloured status badges, a call-to-action button, and a proper footer.

AsyncConfig.java — enables Spring's @Async support with a single annotation.

To enable emails, update application.properties:

spring.mail.username=your@gmail.com
spring.mail.password=your-app-password   # from myaccount.google.com/apppasswords

Or swap in SendGrid/Mailgun SMTP by changing spring.mail.host, port, username, and password.
