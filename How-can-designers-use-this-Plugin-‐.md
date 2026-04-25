## Matching a Figma Design — UI Customisation Guide

### Summary
The plugin ships with no fixed design intentionally. All visual customisation is done through WordPress filter hooks in the child theme. The plugin handles logic, security, OTP, SMS, and email. The designer/developer handles everything visual.

---

### How it works

The plugin exposes two filters specifically for UI customisation:

| Filter | What it controls | Scope |
|---|---|---|
| `erpgulf_otp_form_styles` | All CSS | Shortcode page only |
| `erpgulf_otp_form_html` | Full HTML structure | Both shortcode + /otp-test |
| `erpgulf_test_page_styles` | All CSS | /otp-test page only |
| `erpgulf_test_page_html` | Full HTML structure | /otp-test page only |

All code goes in the **child theme's `functions.php`**. Never edit the plugin files directly. Plugin updates will not affect your customisations.

---

### Step 1 — Extract values from Figma

Before writing any code, collect these values from the Figma file:

```
Colours
  Background page:      #______
  Box background:       #______
  Primary button:       #______
  Button hover:         #______
  Input border:         #______
  Input border focus:   #______
  Error text:           #______
  Success text:         #______
  Heading colour:       #______
  Body text colour:     #______
  Hint text colour:     #______

Typography
  Font family:          ______
  Heading size:         ______
  Body size:            ______
  Button size:          ______
  Hint size:            ______

Spacing & Shape
  Box padding:          ______
  Box width:            ______
  Border radius (box):  ______
  Border radius (btn):  ______
  Border radius (input):______
  Box shadow:           ______
  Input height:         ______
  Button height:        ______
```

---

### Step 2 — Match the CSS

Add this to your child theme `functions.php`.
Replace every value with what you extracted from Figma.

```php
add_filter('erpgulf_otp_form_styles', function($css) {

    return $css . '

        /* ── Page background (only affects /otp-test, not shortcode) ── */
        body {
            background: #f4f4f4;
        }

        /* ── Box wrapper ─────────────────────────────────────────── */
        .otp-box {
            background: #ffffff;
            border-radius: 16px;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.08);
            padding: 40px;
            width: 400px;
            max-width: 100%;
        }

        /* ── Heading ─────────────────────────────────────────────── */
        .otp-box h3 {
            font-family: "Inter", sans-serif;
            font-size: 24px;
            font-weight: 700;
            color: #1a1a2e;
            text-align: center;
            margin: 0 0 8px;
        }

        /* ── Inputs ──────────────────────────────────────────────── */
        .otp-box input[type="text"],
        .otp-box input[type="password"] {
            height: 52px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            font-size: 15px;
            padding: 0 16px;
            transition: border-color 0.2s;
        }
        .otp-box input[type="text"]:focus,
        .otp-box input[type="password"]:focus {
            border-color: #00b894;
            outline: none;
        }

        /* ── Primary button ──────────────────────────────────────── */
        .otp-box button {
            height: 52px;
            background: #00b894;
            border-radius: 8px;
            font-size: 15px;
            font-weight: 600;
            letter-spacing: 0.5px;
            transition: background 0.2s;
        }
        .otp-box button:hover {
            background: #019875;
        }
        .otp-box button:disabled {
            background: #cccccc;
            cursor: not-allowed;
        }

        /* ── Hint text ───────────────────────────────────────────── */
        .otp-hint {
            font-size: 13px;
            color: #888888;
            text-align: center;
            line-height: 1.5;
        }

        /* ── Message (error / success) ───────────────────────────── */
        #otp-msg {
            font-size: 13px;
            font-weight: 600;
            text-align: center;
            min-height: 20px;
            margin-top: 16px;
            line-height: 1.5;
        }

    ';

});
```

---

### Step 3 — Match the HTML layout

If the Figma layout is different from the default structure (logo on top, different label positions, extra elements, RTL layout etc.) replace the HTML using this filter.

```php
add_filter('erpgulf_otp_form_html', function($html) {

    return '
    <div class="otp-box">

        <!-- Logo — replace src with your actual logo path -->
        <img src="' . get_stylesheet_directory_uri() . '/images/logo.svg"
             alt="Logo"
             style="display:block; margin:0 auto 24px; width:120px;">

        <h3>Welcome Back</h3>
        <p class="otp-hint" style="margin-bottom:24px;">Sign in to your account</p>

        <!-- Step 1: identifier -->
        <div id="otp-step-1">
            <label style="font-size:13px;font-weight:600;display:block;margin-bottom:6px;">
                Email, Mobile or Username
            </label>
            <input type="text"
                   id="identifier"
                   placeholder="Enter your email or phone"
                   autocomplete="username" />
            <button id="btn-send">Continue</button>
        </div>

        <!-- Step 2a: OTP input -->
        <div id="otp-step-otp" style="display:none;">
            <p class="otp-hint">A 6-digit code has been sent to your phone and email.</p>
            <label style="font-size:13px;font-weight:600;display:block;margin:16px 0 6px;">
                Verification Code
            </label>
            <input type="text"
                   id="otp-code"
                   placeholder="000000"
                   maxlength="6"
                   autocomplete="one-time-code"
                   style="letter-spacing:8px; font-size:22px; text-align:center;" />
            <button id="btn-verify-otp">Verify &amp; Login</button>
        </div>

        <!-- Step 2b: password input -->
        <div id="otp-step-password" style="display:none;">
            <p class="otp-hint">Enter your password to continue.</p>
            <label style="font-size:13px;font-weight:600;display:block;margin:16px 0 6px;">
                Password
            </label>
            <input type="password"
                   id="password"
                   placeholder="Your password"
                   autocomplete="current-password" />
            <button id="btn-verify-password">Login</button>
        </div>

        <!-- Error / success message -->
        <p id="otp-msg"></p>

    </div>';

});
```

---

### Step 4 — Arabic / RTL layout

If the Figma design is Arabic or RTL:

```php
add_filter('erpgulf_otp_form_html', function($html) {

    return '
    <div class="otp-box" dir="rtl" style="font-family:Tahoma,Arial,sans-serif;">

        <h3>مرحباً بعودتك</h3>
        <p class="otp-hint" style="margin-bottom:24px;">سجّل الدخول إلى حسابك</p>

        <div id="otp-step-1">
            <input type="text"
                   id="identifier"
                   placeholder="البريد الإلكتروني / الجوال / اسم المستخدم"
                   autocomplete="username" />
            <button id="btn-send">متابعة</button>
        </div>

        <div id="otp-step-otp" style="display:none;">
            <p class="otp-hint">تم إرسال رمز التحقق إلى جوالك وبريدك الإلكتروني.</p>
            <input type="text"
                   id="otp-code"
                   placeholder="أدخل الرمز المكوّن من 6 أرقام"
                   maxlength="6"
                   autocomplete="one-time-code" />
            <button id="btn-verify-otp">تحقق وسجّل الدخول</button>
        </div>

        <div id="otp-step-password" style="display:none;">
            <p class="otp-hint">أدخل كلمة المرور للمتابعة.</p>
            <input type="password"
                   id="password"
                   placeholder="كلمة المرور"
                   autocomplete="current-password" />
            <button id="btn-verify-password">تسجيل الدخول</button>
        </div>

        <p id="otp-msg"></p>
    </div>';

});
```

---

### ⚠️ Critical — IDs you must never remove or rename

The plugin JavaScript is wired to these exact IDs.
You can put them inside any HTML structure you want.
You can add classes, wrappers, labels, icons around them.
But these IDs must exist in the rendered HTML or the form will not work.

```
ID                    What it is
────────────────────────────────────────────────────
#otp-step-1           Container shown on page load
#otp-step-otp         Container shown after phone/email lookup
#otp-step-password    Container shown after username lookup
#identifier           The email / phone / username input field
#otp-code             The 6-digit OTP input field
#password             The password input field
#btn-send             The Continue button (step 1)
#btn-verify-otp       The Verify & Login button (step 2a)
#btn-verify-password  The Login button (step 2b)
#otp-msg              The paragraph that shows errors and success messages
```

You can freely rename or restyle:
```
.otp-box      The outer wrapper class
.otp-hint     The small hint text class
All CSS       All visual properties
All labels    All visible text, placeholders, button labels
All wrappers  Any divs, sections, or elements around the above IDs
```

---

### Step 5 — Load a custom font from Figma

If the Figma design uses a Google Font or a custom font:

```php
// Load the font
add_action('wp_enqueue_scripts', function() {
    wp_enqueue_style(
        'otp-figma-font',
        'https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap'
    );
});

// Apply it in the styles filter
add_filter('erpgulf_otp_form_styles', function($css) {
    return $css . '
        .otp-box, .otp-box input, .otp-box button {
            font-family: "Inter", sans-serif;
        }
    ';
});
```

---

### Step 6 — Test your changes

After applying your filters:

```
1. Visit yoursite.com/otp-test
   → Confirm visual matches Figma
   → Confirm the form still works end to end

2. Visit your shortcode page (e.g. yoursite.com/login)
   → Confirm theme header and footer appear
   → Confirm form sits correctly inside the page layout
   → Confirm form still works end to end

3. Test on mobile
   → Check the box width does not overflow on small screens
   → Add max-width: 100% and box-sizing: border-box if needed

4. Test RTL if applicable
   → Check text alignment
   → Check input direction
   → Check button alignment
```

---

### Common issues

**Form works but looks unstyled**
Your filter is returning nothing. Make sure you have `return` in your function.

**CSS not applying**
Add `!important` to the specific rule or check specificity. The theme CSS may be overriding the plugin baseline CSS.

**Form does not respond to clicks after HTML change**
You removed or renamed one of the required IDs listed above. Check all IDs are present.

**Step 2 never appears after clicking Continue**
The `#otp-step-1`, `#otp-step-otp`, or `#otp-step-password` containers are missing from your HTML. The JS hides and shows these by ID.

**Font not loading**
Enqueue the font in `wp_enqueue_scripts`, not inside the styles filter string.

---

### Full working example — minimal Figma match

This is a complete drop-in example. Replace colour values with your Figma values.

```php
// child-theme/functions.php

add_filter('erpgulf_otp_form_styles', function($css) {
    return $css . '
        .otp-box {
            background: #ffffff;
            border-radius: 16px;
            box-shadow: 0 8px 32px rgba(0,0,0,0.08);
            padding: 40px;
            width: 420px;
        }
        .otp-box h3 {
            font-size: 22px;
            font-weight: 700;
            color: #111;
            margin: 0 0 24px;
        }
        .otp-box input[type="text"],
        .otp-box input[type="password"] {
            height: 50px;
            border: 1.5px solid #ddd;
            border-radius: 10px;
            font-size: 15px;
        }
        .otp-box input:focus {
            border-color: #6c63ff;
            outline: none;
        }
        .otp-box button {
            height: 50px;
            background: #6c63ff;
            border-radius: 10px;
            font-size: 15px;
            font-weight: 600;
        }
        .otp-box button:hover { background: #5a52d5; }
    ';
});

add_filter('erpgulf_otp_form_html', function($html) {
    return '
    <div class="otp-box">
        <h3>Sign In</h3>

        <div id="otp-step-1">
            <input type="text" id="identifier"
                   placeholder="Email, phone or username"
                   autocomplete="username" />
            <button id="btn-send">Continue &rarr;</button>
        </div>

        <div id="otp-step-otp" style="display:none;">
            <p class="otp-hint">Code sent to your phone and email.</p>
            <input type="text" id="otp-code"
                   placeholder="6-digit code"
                   maxlength="6" autocomplete="one-time-code" />
            <button id="btn-verify-otp">Verify &amp; Login</button>
        </div>

        <div id="otp-step-password" style="display:none;">
            <p class="otp-hint">Enter your password.</p>
            <input type="password" id="password"
                   placeholder="Password"
                   autocomplete="current-password" />
            <button id="btn-verify-password">Login</button>
        </div>

        <p id="otp-msg"></p>
    </div>';
});
```

---

### Where to put the code

```
your-wordpress/
  wp-content/
    themes/
      your-child-theme/
        functions.php   ← all of the above goes here
```

Never put it in:
- The plugin files (wiped on plugin update)
- The parent theme files (wiped on theme update)
- wp-config.php

---

### Summary

```
Plugin owns:    Logic, OTP, SMS, Email, Security, JavaScript
Designer owns:  Everything visual — CSS, HTML structure, fonts, colours, layout

Bridge:         erpgulf_otp_form_styles  (CSS)
                erpgulf_otp_form_html    (HTML)

Rule:           Keep the 9 element IDs. Change everything else freely.
```