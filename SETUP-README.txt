NANAVATI JSW MOTORS – LIVE TRACKING LANDING PAGE

FILES
- index.html: responsive landing page with YouTube IFrame API events, GA4 events, Meta Pixel events and WhatsApp CTAs.
- jsw-motors-logo.jpeg: logo image supplied in the conversation.

BEFORE PUBLISHING (REQUIRED)
1. Open index.html in a text editor.
2. Replace both occurrences of G-XXXXXXXXXX with your GA4 Measurement ID (GA4 > Admin > Data streams > Web).
3. Replace both occurrences of 000000000000000 with your Meta Pixel ID. If you do not use Meta Pixel, remove the Meta Pixel script block and fbq calls.
4. Replace 91XXXXXXXXXX with Nanavati JSW Motors' WhatsApp number, digits only (example format: 919876543210).
5. Update the test-drive CTA destination/message if you use a separate booking form.
6. Upload index.html and jsw-motors-logo.jpeg together into the same folder on your website, e.g. https://yourdomain.com/jsw-live/

TRACKED EVENTS
- landing_page_view
- youtube_video_play
- youtube_video_pause
- youtube_video_progress (25, 50, 75)
- youtube_video_complete
- whatsapp_enquiry_click
- test_drive_click

ATTRIBUTION
Append UTMs to the landing page URL, e.g.
?utm_source=whatsapp&utm_medium=broadcast&utm_campaign=jsw_the_beginning_live&utm_content=customer_list

IMPORTANT LIMITATIONS
- This tracks video activity for visitors who play the embedded player on this landing page, subject to browser/privacy/ad-blocking restrictions.
- It does NOT provide JSW Motors INDIA's channel-wide views, total live viewers, YouTube Studio watch time, or traffic from viewers who watch directly on YouTube.
- A click on the YouTube fallback link is not a confirmed video view.
- Test the page after publishing using GA4 DebugView/Realtime and Meta Events Manager Test Events.
