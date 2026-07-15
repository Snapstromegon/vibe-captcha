# Captcha Breaker

This demo is about [this Reddit post](https://www.reddit.com/r/webdev/comments/1uxfzav/comment/oxrhfqr/), which is a "new" Captcha tool that IMO doesn't really work.

This implementation showcases the flaws with the idea and is implemented quick and dirty in JS (with Tesseract for OCR). It's able to solve the captcha live in 60FPS.

![](./DEMO.png)

## What this does

I reimplemented the animation, because the original Captcha isn't available for free. But all the pixel analysis it's running could easily be done in browser automations like Playwright or even via a screen capture.

The right canvas shows the output after the analysis step which is then fed into the OCR engine.

The time in the detection at the bottom is measured from grabbing the output of the Captcha to finishing the OCR.
