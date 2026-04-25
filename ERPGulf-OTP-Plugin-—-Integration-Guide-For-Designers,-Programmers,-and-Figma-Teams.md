<html><head></head><body><h1>ERPGulf OTP Plugin — Integration Guide</h1>
<p><strong>For Designers, Programmers, and Figma Teams</strong><br>
<strong>Plugin Version:</strong> 4.6.0<br>
<strong>Author:</strong> Farook K — https://medium.com/nothing-big<br>
<strong>Support:</strong> support@erpgulf.com</p>
<hr>
<h2>Before You Start — Read This First</h2>
<p>This plugin handles everything behind the scenes:</p>
<ul>
<li>Finding users by phone, email, or username</li>
<li>Generating and storing the 6-digit OTP</li>
<li>Sending SMS via ExpertTexting</li>
<li>Sending bilingual email via Oracle OCI SMTP</li>
<li>Verifying the code</li>
<li>Logging the user in securely</li>
</ul>
<p><strong>Your job is everything the user sees and experiences.</strong></p>
<p>You never need to touch the plugin files. Everything is exposed through three channels:</p>
<pre><code>1. PHP Filters &amp; Actions    → for backend developers and theme developers
2. JavaScript API           → for frontend developers and modal integrations
3. CSS &amp; HTML Filters       → for designers and Figma teams
</code></pre>
<p>The plugin is installed and configured by the site owner before it reaches you. Credentials, SMS settings, and email settings are already saved in the admin panel. You start from the visual layer.</p>
<hr>
<h2>Who Should Read Which Section</h2>

Role | Read
-- | --
Figma designer | Section 1, Section 2
Frontend / JS developer | Section 3, Section 4
Theme / PHP developer | Section 5, Section 6
Full-stack developer | Everything


<hr>
<h2>Filter usage pattern</h2>
<pre><code class="language-php">// Always: receive the value, change it, return it
add_filter('erpgulf_FILTER_NAME', function($value, $extra_param) {

    // Change $value
    $value = 'your new value';

    return $value; // ← MUST return something or the value becomes null

}, 10, 2); // 10 = priority, 2 = number of parameters
</code></pre>
<h2>Action usage pattern</h2>
<pre><code class="language-php">// Always: receive the data, do something, return nothing
add_action('erpgulf_ACTION_NAME', function($param1, $param2) {

    // Do something
    error_log("Something happened: {$param1}");

    // No return needed

}, 10, 2); // 10 = priority, 2 = number of parameters
</code></pre>
<hr>
<h2>Common combinations</h2>
<h3>Full Arabic site</h3>
<pre><code class="language-php">// Translate all errors
add_filter('erpgulf_error_messages', function($msg, $type) {
    return [
        'number_not_found' =&gt; 'لم نجد حساباً بهذه البيانات.',
        'invalid_code'     =&gt; 'الرمز غير صحيح.',
        'expired_code'     =&gt; 'انتهت صلاحية الرمز.',
        'session_lost'     =&gt; 'انتهت الجلسة.',
        'wrong_password'   =&gt; 'كلمة المرور غير صحيحة.',
        'send_failed'      =&gt; 'تعذّر إرسال الرمز.',
    ][$type] ?? $msg;
}, 10, 2);

// Arabic SMS
add_filter('erpgulf_otp_message_text', function($msg, $otp, $phone, $uid) {
    return "رمز تسجيل الدخول: {$otp}. صالح 5 دقائق. لا تشاركه.";
}, 10, 4);
</code></pre>
<h3>Role-based redirect</h3>
<pre><code class="language-php">add_filter('erpgulf_redirect_after_login', function($url, $user_id) {
    if (user_can($user_id, 'manage_options'))  return admin_url();
    if (user_can($user_id, 'shop_manager'))    return admin_url('admin.php?page=wc-orders');
    return home_url('/my-account/');
}, 10, 2);
</code></pre>
<h3>Loyalty points on login</h3>
<pre><code class="language-php">add_action('erpgulf_user_logged_in', function($user_id, $method) {
    $today = current_time('Y-m-d');
    if (get_user_meta($user_id, 'last_points_award', true) !== $today) {
        $pts = (int) get_user_meta($user_id, 'loyalty_points', true);
        update_user_meta($user_id, 'loyalty_points', $pts + 10);
        update_user_meta($user_id, 'last_points_award', $today);
    }
}, 10, 2);
</code></pre>
<h3>Brute force protection</h3>
<pre><code class="language-php">add_action('erpgulf_verify_otp_failed', function($user_id, $submitted, $stored) {
    $fails = (int) get_user_meta($user_id, 'otp_fail_count', true) + 1;
    update_user_meta($user_id, 'otp_fail_count', $fails);
    if ($fails &gt;= 3) {
        delete_user_meta($user_id, 'erpgulf_current_otp');
        delete_user_meta($user_id, 'erpgulf_otp_expiry');
        update_user_meta($user_id, 'otp_fail_count', 0);
        wp_mail(get_option('admin_email'), 'OTP Alert', "User {$user_id} failed 3 times.");
    }
}, 10, 3);
</code></pre>
<hr>
<h1>SECTION 6 — For PHP / Theme Developers: Adding New Providers</h1>
<p>The plugin uses a provider pattern. Each provider is one PHP file with one function. You can swap or add providers without touching any existing file.</p>
<hr>
<h2>SMS Provider Contract</h2>
<pre><code>File:      {name}-provider.php  (in the plugin folder)
Function:  erpgulf_send_sms_{name}( string $phone, int $otp, array $settings ): array
Returns:   [ 'success' =&gt; true ]
        or [ 'success' =&gt; false, 'message' =&gt; 'Reason for failure' ]

$settings contains:
    message_en    Resolved English message text
    message_ar    Resolved Arabic message text
    user_id       WordPress user ID
    country_code  Default country code from settings
</code></pre>
<p><strong>Always apply the SMS text filter inside your provider</strong> so the <code>erpgulf_otp_message_text</code> hook works with your provider:</p>
<pre><code class="language-php">$message = (string) apply_filters('erpgulf_otp_message_text',
    $settings['message_en'] ?? "Your code: {$otp}",
    $otp,
    $phone,
    $settings['user_id'] ?? 0
);
</code></pre>
<hr>
<h2>Email Provider Contract</h2>
<pre><code>File:      {name}-provider.php  (in the plugin folder)
Function:  erpgulf_send_email_{name}( string $email, int $otp, array $settings ): array
Returns:   [ 'success' =&gt; true ]
        or [ 'success' =&gt; false, 'message' =&gt; 'Reason for failure' ]

$settings contains:
    subject      Resolved email subject
    message_en   Resolved English body text
    message_ar   Resolved Arabic body text

Use erpgulf_build_email_body($otp, $msg_en, $msg_ar) for the
bilingual HTML template — keeps email design consistent.
</code></pre>
<hr>
<h2>Adding a Provider (3 steps)</h2>
<p><strong>Step 1 — Create the file</strong> in the plugin folder<br>
<strong>Step 2 — Load it</strong> in <code>erpgulf-otp-login.php</code>:</p>
<pre><code class="language-php">require_once plugin_dir_path(__FILE__) . 'your-provider.php';
</code></pre>
<p><strong>Step 3 — Call it</strong> in <code>erpgulf_handle_send_otp()</code> replacing the existing call.</p>
<hr>
<h1>Quick Reference Card</h1>
<h2>The 9 Element IDs (never rename)</h2>
<pre><code>#otp-step-1           #otp-step-otp         #otp-step-password
#identifier           #otp-code             #password
#btn-send             #btn-verify-otp       #btn-verify-password
#otp-msg
</code></pre>
<h2>The 8 PHP Filters</h2>
<pre><code>erpgulf_otp_form_styles        erpgulf_otp_form_html
erpgulf_test_page_styles       erpgulf_test_page_html
erpgulf_otp_message_text       erpgulf_error_messages
erpgulf_redirect_after_login   erpgulf_clean_phone
</code></pre>
<h2>The 4 PHP Actions</h2>
<pre><code>erpgulf_before_save_settings   erpgulf_after_send_otp
erpgulf_user_logged_in         erpgulf_verify_otp_failed
</code></pre>
<h2>The 3 JS API Methods</h2>
<pre><code>ERPGulfOTP.sendOTP(identifier, onSuccess, onError)
ERPGulfOTP.verifyOTP(userId, code, onSuccess, onError)
ERPGulfOTP.verifyPassword(userId, password, onSuccess, onError)
</code></pre>
<h2>The 4 DOM Events</h2>
<pre><code>erpgulf:otp:sent        erpgulf:otp:verified
erpgulf:otp:failed      erpgulf:login:error
</code></pre>
<h2>The 2 Shortcodes</h2>
<pre><code>[erpgulf_otp_form]     Drop into any page
yoursite.com/otp-test  Private developer test page
</code></pre>
<hr>
<h2>Support</h2>
<p><strong>Author:</strong> Farook K — https://medium.com/nothing-big<br>
<strong>Email:</strong> support@erpgulf.com<br>
<strong>Articles:</strong> https://app.erpgulf.com/en/articles<br>
<strong>Blog:</strong> https://app.erpgulf.com/blog<br>
<strong>Docs &amp; Hosting:</strong> https://docs.claudion.com/</p></body></html>