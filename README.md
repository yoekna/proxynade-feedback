# Proxynade.net

- Recommended colour pallete for home page:
![img.png](imgs/img.png)

```css
/* ── Orange × Cyan — Dark Mode Palette ── */

:root {
  /* Backgrounds */
  --color-bg-base:     #0D0D0F;
  --color-bg-surface:  #141417;
  --color-bg-elevated: #1C1C21;
  --color-bg-border:   #2A2A32;

  /* Primary — Orange */
  --color-orange-vivid: #FF6B1A;
  --color-orange-core:  #E55C0E;
  --color-orange-soft:  #FF8C42;
  --color-orange-tint:  #3D2010;

  /* Accent — Cyan */
  --color-cyan-vivid: #00D4E8;
  --color-cyan-core:  #00B8C8;
  --color-cyan-soft:  #5DE8F5;
  --color-cyan-tint:  #052C30;

  /* Text & Neutrals */
  --color-text-primary:   #F0EFFF;
  --color-text-secondary: #9E9EB8;
  --color-text-muted:     #5C5C78;
  --color-amber:          #FFB347;

  /* Gradient */
  --gradient-hero: linear-gradient(90deg, #FF6B1A, #00D4E8);
}
```


# Navbar

![img_2.png](imgs/img_2.png)
- Make the navigation buttons (Servers, proxies, legal, contact) text-centered vertically so it is inline with the Proxynade Logo & (Login,register button)

![img_1.png](imgs/img_1.png)

- Add a background to login buton with some transparency, so the register button still stands out more

- Use Vivid background for register, and soft background for login, and use Dark-text for both.
- Try a shadow on the buttons


# Main Page
- Dedicated Servers
- Make the server choice more interactive for the user.

Make it so the top right of the server container has the Price term (Monthly, Quarterly, Yearly) and have yearly default ticked with the Price/Month displayed 

### Server Selection

![img_3.png](imgs/img_3.png)


### Proxy Selection
- Make the proxy choice more interactive for the user and guide them towards "Buy Now"
![img_5.png](imgs/img_5.png)


# Register Page
- Simplify the form and make it smaller. (Reduces bounce rate)
  - If the form is big the user might think, uuuhhhh fuck this , this seems like a lot to fill in.

#### Splitting the form up into 2 pages (only POST data on second page)
![img_6.png](imgs/img_6.png)

- Could add Google OAUTH login for fast signup too.
- And after registering you could make it so the user can enter Full name / Discord ID before making a purchase instead.
- By the time the user has got to the payment area, they are much more likely to enter full name + discord ID than if they are just trying to signup / login



## Login flow

- Make it so you can login without verifying your email.
- Registering should return the session cookie and log you right in, you could add an alert box popup saying your email is unverified - Verify it now

## Authenticated pages
- I really like the design and layout for auth pages already, looks really good.
- only 1 thing i would change is adding the Slider bar for buying proxies.

![img_1.png](imgs/img_1_final.png)
