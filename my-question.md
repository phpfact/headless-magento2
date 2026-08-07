# Technical Q&A Documentation: Smartwave Porto Theme License Verification & Localhost Behavior

**Document Location:** `/var/www/Docker/headless-magento2/my-question.md`  
**Target Codebase:** `Smartwave_Porto`  
**Target File:** `app/code/Smartwave/Porto/Helper/Data.php`  

---

## Table of Contents
1. [Question 1: Localhost Behavior & Feature Availability](#question-1-localhost-behavior--feature-availability)
   - [Question Statement](#11-question-statement)
   - [Comprehensive Answer (English)](#12-comprehensive-answer-english)
   - [Detailed Code Flow & Analysis](#13-detailed-code-flow--analysis)
   - [Feature Availability Matrix](#14-feature-availability-matrix)
   - [Comprehensive Answer (Hinglish Summary)](#15-comprehensive-answer-hinglish-summary)
2. [Question 2: Valid Purchase Code Execution & `$save` Parameter Deep Dive](#question-2-valid-purchase-code-execution--save-parameter-deep-dive)
   - [Question Statement](#21-question-statement)
   - [Role of `$_checkedPurchaseCode` Property](#22-role-of-_checkedpurchasecode-property)
   - [Purpose of the `$save` Parameter](#23-purpose-of-the-save-parameter)
   - [Line-by-Line Execution Analysis (100% Valid Code & `$save = true`)](#24-line-by-line-execution-analysis-100-valid-code--save--true)
   - [Database Persistence & Hash Logic](#25-database-persistence--hash-logic)
   - [Hinglish Line-by-Line Summary](#26-hinglish-line-by-line-summary)

---

## Question 1: Localhost Behavior & Feature Availability

### 1.1 Question Statement

> **English:**  
> My code is running on localhost because I have added my IP address / Docker container's `REMOTE_ADDR` to the whitelist in `isLocalhost()`.  
> Will any feature of the Porto theme be disabled, restricted, or behave differently because of running on localhost? Are all theme features (such as Demo Import, CMS Import, layout settings, and CSS generation) 100% accessible?  
>  
> **Hinglish:**  
> Mera code localhost par run ho raha hai kyunki mene apni IP / Docker container ki `REMOTE_ADDR` ko `isLocalhost()` function ke whitelist me add kar diya hai.  
> Kya iss wajah se Porto theme ka koi bhi feature disable, restrict ya alag tarike se behave karega? Kya saare features (jaise Demo Import, CMS Import, CSS Generation) 100% chalenge?

---

### 1.2 Comprehensive Answer (English)

**No, absolutely NO theme features are disabled, restricted, or blocked.**

When `isLocalhost()` returns `true`, all theme functionality—including Demo Imports, CMS Pages/Blocks Imports, CSS File Generation, Header/Footer customization, Megamenu options, and Speed Optimization—remains **100% fully accessible and functional**.

The authors of the Porto theme explicitly included the `isLocalhost()` check so that developers can build, test, and run Magento stores locally in Docker or development environments without needing an active Envato purchase code or contacting external licensing servers.

---

### 1.3 Detailed Code Flow & Analysis

#### Code Block: `Smartwave\Porto\Helper\Data::isLocalhost()` (Lines 103–122)
```php
public function isLocalhost() {
    $whitelist = array(
        '127.0.0.1',
        '::1',
        '172.17.0.1',
        '172.18.0.1',
        '172.19.0.1',
        '172.20.0.1',
        '172.29.0.1',
        '10.42.0.43'
    );

    $remote_addr = isset($_SERVER['REMOTE_ADDR']) ? $_SERVER['REMOTE_ADDR'] : '';

    if (in_array($remote_addr, $whitelist) || strpos($remote_addr, '172.') === 0 || strpos($remote_addr, '192.168.') === 0 || strpos($remote_addr, '10.') === 0) {
        return true;
    }

    return false;
}
```

#### What Happens When `isLocalhost()` Returns `true`?

1. **In `checkPurchaseCode()` (Lines 39–42):**
   ```php
   public function checkPurchaseCode($save = false) {
       if($this->isLocalhost()){
           return "localhost";
       }
   ```
   * The function immediately halts on line 41 and returns the string `"localhost"`.
   * **Effect:** It completely bypasses `curlPurchaseCode()`. No HTTP/cURL requests are sent to `portotheme.com`.

2. **In `SavePortoLicense.php` Observer (Lines 42–46):**
   ```php
   $check = $this->_helper->checkPurchaseCode(true);
   if($check && $check != "localhost") {
       $this->_messageManager->getMessages(true);
       $this->_messageManager->addSuccess( 'Smartwave Porto Theme was activated!' );
   }
   ```
   * Because `$check` equals `"localhost"`, the condition `$check != "localhost"` evaluates to `false`.
   * **Effect:** It skips adding the success notification message *"Smartwave Porto Theme was activated!"* into Magento's Admin UI alert stack. This message is purely cosmetic and does not govern any backend permissions or feature toggles.

---

### 1.4 Feature Availability Matrix

| Theme Feature / Capability | Class / File | License Dependent? | Status on Localhost |
| :--- | :--- | :--- | :--- |
| **Demo Installer** | `Smartwave\Porto\Model\Import\Demo` | ❌ No | ✅ 100% Functional |
| **CMS Blocks & Pages Installer** | `Smartwave\Porto\Model\Import\Cms` | ❌ No | ✅ 100% Functional |
| **CSS File Generator** | `Smartwave\Porto\Model\Cssconfig\Generator` | ❌ No | ✅ 100% Functional |
| **Header & Footer Customization** | `Smartwave\Porto\Helper\Data` | ❌ No | ✅ 100% Functional |
| **Speed Optimization Settings** | `Smartwave\Porto\etc\adminhtml\system.xml` | ❌ No | ✅ 100% Functional |
| **Megamenu & Product Views** | `Smartwave\Megamenu\Block\Topmenu` | ❌ No | ✅ 100% Functional |
| **Remote cURL Verification** | `Smartwave\Porto\Helper\Data` | Yes | 🚫 Skipped (Bypassed) |
| **Admin Activation Toast Banner** | `SavePortoLicense.php` | Yes | 🚫 Suppressed |

---

### 1.5 Comprehensive Answer (Hinglish Summary)

**Kuchh bhi disable nahi hota! Saare features 100% chalenge.**

Jab `isLocalhost()` function `true` return karta hai:
1. `checkPurchaseCode()` line 41 par hi exit ho kar `"localhost"` string return kar deta hai.
2. `curlPurchaseCode()` call hi nahi hota, yaani external server (`portotheme.com`) par koi request nahi jati.
3. Theme activation ka Admin notification banner *"Smartwave Porto Theme was activated!"* nahi dikhta (kyunki woh sirf live verified domains ke liye hota hai).
4. Par **Demo Import**, **CMS Import**, **CSS Generation**, aur saare **Layout/Design Settings** bina kisi purchase code ke 100% kaam karte hain.

---

## Question 2: Valid Purchase Code Execution & `$save` Parameter Deep Dive

### 2.1 Question Statement

> **English:**  
> If the purchase code is 100% correct and valid, what exactly does the `checkPurchaseCode()` function do?  
> Please explain the execution line-by-line.  
> Also, explain the exact purpose of the `$save` variable and what it is used for, along with the role of the `$_checkedPurchaseCode` class property.  
>  
> **Hinglish:**  
> Agar purchase code 100% sahi aur valid hai, toh `checkPurchaseCode()` function step-by-step kya karta hai? Line-by-line explain karein.  
> Saath hi, `$save` variable ka exact purpose kya hai aur `$_checkedPurchaseCode` class property ka kya role hai?

---

### 2.2 Role of `$_checkedPurchaseCode` Property

`$_checkedPurchaseCode` is **NOT a function**. It is a `private` class variable (property) declared at **Line 16** of `app/code/Smartwave/Porto/Helper/Data.php`:

```php
private $_checkedPurchaseCode;
```

**Purpose:** It acts as an in-memory runtime cache property. Once `checkPurchaseCode()` computes the license status (`"verified"`, `""`, or `"localhost"`), it stores the value in `$this->_checkedPurchaseCode`. If `checkPurchaseCode()` is called multiple times during a single PHP request lifecycle, it reuses this variable instead of recalculating or re-querying the database.

---

### 2.3 Purpose of the `$save` Parameter

The `$save` parameter is a boolean flag (`$save = false` by default):

1. **`$save = true` (Admin Save Mode):**
   * **Trigger:** Executed only when an administrator saves the Porto License tab in Magento Admin Panel (`SavePortoLicense.php`).
   * **Role:** Triggers live external cURL requests to `https://www.portotheme.com/envato/verify_purchase_new.php`. Extracts the site domain, registers the code on Smartwave's remote server, creates a `base64_encode($code)` hash, and saves it into Magento's `core_config_data` database table.

2. **`$save = false` (Normal Page View Mode - Default):**
   * **Trigger:** Executed on standard page requests.
   * **Role:** Does **NOT** make any network calls. It compares the database purchase code against the stored base64 confirmation hash (`base64_encode($code) == $code_confirm`). This ensures page load times remain fast without cURL latency.

---

### 2.4 Line-by-Line Execution Analysis (100% Valid Code & `$save = true`)

Below is the complete line-by-line walkthrough of `checkPurchaseCode()` in `app/code/Smartwave/Porto/Helper/Data.php` (Lines 39–83) when a **100% valid purchase code** is submitted on a live server with `$save = true`:

```php
39: public function checkPurchaseCode($save = false) {
```
> **Line 39:** Function declaration receiving `$save = true`.

```php
40:     if($this->isLocalhost()){
41:         return "localhost";
42:     }
```
> **Lines 40–42:** Calls `$this->isLocalhost()`. On a live domain, this returns `false`, so lines 41–42 are skipped.

```php
43:     if(!$this->_checkedPurchaseCode){
```
> **Line 43:** Checks if `$this->_checkedPurchaseCode` is empty (uncached). Evaluates to `true` and enters the block.

```php
44:         $code = $this->scopeConfig->getValue('porto_license/general/purchase_code')?$this->scopeConfig->getValue('porto_license/general/purchase_code'):'';
45:         $code_confirm = $this->scopeConfig->getValue('porto_license/general/purchase_code_confirm')?$this->scopeConfig->getValue('porto_license/general/purchase_code_confirm'):'';
```
> **Lines 44–45:** Reads the raw purchase code (`$code`) and the existing base64 confirmation token (`$code_confirm`) from system configuration.

```php
47:         if($save) {
```
> **Line 47:** Evaluates `$save`. Since `$save` is `true`, execution enters the live cURL registration block.

```php
48:             $site_url = $this->scopeConfig->getValue('web/unsecure/base_url');
49:             $domain = trim(preg_replace('/^.*?\\/\\/(.*)?\\//', '$1', $site_url));
50:             if(strpos($domain, "/"))
51:                 $domain = substr($domain, 0, strpos($domain, "/"));
```
> **Lines 48–51:** Fetches `web/unsecure/base_url` (e.g. `https://example.com/store/`) and parses it down to a clean domain string (e.g. `example.com`).

```php
52:             if(!$code || base64_encode($code) != $code_confirm) {
53:                 $this->curlPurchaseCode(base64_decode($code_confirm), "", "remove");
54:             }
```
> **Lines 52–54:** Checks if the user changed or cleared the purchase code compared to the stored token (`$code_confirm`). If a previous code was active, it sends a cURL request with `act="remove"` to deregister the old code from Smartwave's remote database.

```php
55:             if($code) {
56:                 $result = $this->curlPurchaseCode($code, $domain, "add");
```
> **Lines 55–56:** Since `$code` is present, calls `curlPurchaseCode($code, $domain, "add")`. This executes an HTTPS GET request to:  
> `https://www.portotheme.com/envato/verify_purchase_new.php?item=9725864&version=m2&code={$code}&domain={$domain}&act=add`  
> Decodes the JSON response into `$result`.

```php
57:                 if(!$result || $result['result'] == 0) {
...
62:                 } else if($result['result'] == 1) {
63:                     $code_confirm = base64_encode($code);
64:                     $this->_checkedPurchaseCode = "verified";
65:                 }
```
> **Lines 62–65:** Because the purchase code is **100% valid**, Smartwave's server returns `{"result": 1}`.  
> - **Line 63:** Encodes the valid code (`base64_encode($code)`) and assigns it to `$code_confirm`.  
> - **Line 64:** Sets the class property `$this->_checkedPurchaseCode = "verified"`.

```php
75:             $this->_configFactory->saveConfig('porto_license/general/purchase_code_confirm',$code_confirm,"default",0);
```
> **Line 75:** Writes `$code_confirm` into Magento's `core_config_data` database table under the path `porto_license/general/purchase_code_confirm`.

```php
82:     return $this->_checkedPurchaseCode;
83: }
```
> **Line 82:** Returns `"verified"`.

---

### 2.5 Database Persistence & Hash Logic

| Database Path | Value Stored | Description |
| :--- | :--- | :--- |
| `porto_license/general/purchase_code` | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` | Raw Envato purchase code entered by admin. |
| `porto_license/general/purchase_code_confirm` | `eHh4eHh4eHgteHh4eC...` | Base64-encoded string of the verified purchase code used for offline validation. |

---

### 2.6 Hinglish Line-by-Line Summary

1. **Line 39:** Function start hota hai (`$save = true`).
2. **Lines 40-42:** Live server hone par `isLocalhost()` `false` return karta hai, code aage badhta hai.
3. **Lines 44-45:** Admin setting se purchase code aur pehle se saved encoded token read karta hai.
4. **Lines 48-51:** Store URL me se `http://` aur slashes hata kar clean domain (`example.com`) alag karta hai.
5. **Lines 52-54:** Agar purana code change hua tha, toh `act="remove"` bhej kar purane code ko Smartwave server se deregister karta hai.
6. **Line 56:** Smartwave server ko `act="add"` ka cURL request bhejta hai.
7. **Line 62:** Code valid hone par server `{"result": 1}` bhejta hai.
8. **Line 63:** Valid code ka base64 encode karke `$code_confirm` me rakhta hai.
9. **Line 64:** `$this->_checkedPurchaseCode` ko `"verified"` set karta hai.
10. **Line 75:** `$code_confirm` hash ko Magento database (`core_config_data`) me save kar deta hai.
11. **Line 82:** `"verified"` string return kar deta hai.
