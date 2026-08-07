# Technical Audit & Security Report: Tracking, Verification, and External Communications in Smartwave Porto Theme

**Document Reference:** `AUDIT_TRACKING_REPORT.md`  
**Classification:** Internal Technical Documentation & Security Code Audit  
**Module Scope:** `Smartwave_Porto`, `Smartwave_Core`, `Smartwave_Socialfeeds`  
**Target Environment:** Magento 2  

---

## Executive Summary

This document serves as the official internal technical documentation and security audit report for the **Smartwave Porto Theme** within this Magento 2 environment. It provides a complete line-by-line audit of all domain reporting mechanisms, purchase code verifications, external API calls, cURL requests, observers, admin configuration fields, and external network interactions.

This audit is intended for internal developers, technical leads, and security auditors to understand the exact architecture, data flows, external dependencies, and operational mechanisms implemented by Smartwave.

---

## Table of Contents

1. [Architecture & System Overview](#1-architecture--system-overview)
2. [Domain Tracking & Purchase Code Verification Audit](#2-domain-tracking--purchase-code-verification-audit)
   - [Finding 1: License Verification & cURL Transmission (Porto Helper Data)](#finding-1-license-verification--curl-transmission-porto-helper-data)
   - [Finding 2: System Configuration Observer (SavePortoLicense)](#finding-2-system-configuration-observer-saveportolicense)
   - [Finding 3: Admin UI Purchase Code Masking Script (jsinit.phtml)](#finding-3-admin-ui-purchase-code-masking-script-jsinitphtml)
3. [Admin Feed Notification External Communications](#3-admin-feed-notification-external-communications)
   - [Finding 4: Smartwave Admin Feed RSS Sync (Core Feed Model)](#finding-4-smartwave-admin-feed-rss-sync-core-feed-model)
4. [Third-Party External Network Communications](#4-third-party-external-network-communications)
   - [Finding 5: Social Feeds Facebook Graph Integration (Socialfeeds Helper)](#finding-5-social-feeds-facebook-graph-integration-socialfeeds-helper)
   - [Finding 6: Social Feeds Flickr REST API Integration (flickrphotos.phtml)](#finding-6-social-feeds-flickr-rest-api-integration-flickrphotosphtml)
5. [Configuration & XML Dependency Map](#5-configuration--xml-dependency-map)
6. [Summary Table of External Communications](#6-summary-table-of-external-communications)

---

## 1. Architecture & System Overview

The theme uses three primary modules for handling backend configuration, system events, licensing, and external requests:

1. **`Smartwave_Porto`**: Contains theme layout configurations, activation settings, and domain verification helpers.
2. **`Smartwave_Core`**: Contains core administrative notification extensions (RSS feeds).
3. **`Smartwave_Socialfeeds`**: Contains frontend widget integrations that issue external HTTP/cURL calls to third-party platforms (Facebook, Flickr).

---

## 2. Domain Tracking & Purchase Code Verification Audit

### Finding 1: License Verification & cURL Transmission (Porto Helper Data)

#### Summary
`Smartwave\Porto\Helper\Data` contains the primary business logic for extracting the store's base domain, comparing purchase codes, and transmitting purchase code details along with the store's domain name to an external remote endpoint via cURL.

#### File Location
- **File Path:** `app/code/Smartwave/Porto/Helper/Data.php`
- **Module:** `Smartwave_Porto`
- **Namespace:** `Smartwave\Porto\Helper`
- **Class Name:** `Data` (extends `\Magento\Framework\App\Helper\AbstractHelper`)

#### Function 1.1: `curlPurchaseCode`
- **Method Visibility:** `public`
- **Line Numbers:** 84–102
- **Purpose:** Initiates an HTTPS cURL GET request to Smartwave's remote verification endpoint (`portotheme.com`), sending the user's purchase code, current domain name, theme item ID, and activation action.
- **Execution Flow:**
  - **Caller / Parent Function:** `Smartwave\Porto\Helper\Data::checkPurchaseCode()`
  - **Child Functions:** `curl_init()`, `curl_setopt()`, `curl_exec()`, `json_decode()`
  - **Trigger:** System configuration save event under section `porto_license` in Magento Admin Panel.

#### Function 1.2: `checkPurchaseCode`
- **Method Visibility:** `public`
- **Line Numbers:** 39–83
- **Purpose:** Reads configured purchase code values from Magento database config (`core_config_data`), strips URL protocols to extract the clean domain name, verifies localhost exemptions, triggers cURL requests, handles success/failure response codes, and manages admin success/warning alert messages.
- **Execution Flow:**
  - **Caller / Parent Function:** `Smartwave\Porto\Observer\SavePortoLicense::execute()`
  - **Child Functions:** `isLocalhost()`, `curlPurchaseCode()`, `scopeConfig->getValue()`, `_configFactory->saveConfig()`, `_messageManager->addWarning()`, `_messageManager->addSuccess()`
  - **Trigger:** Admin configuration save of the `porto_license` section.

#### Function 1.3: `isLocalhost`
- **Method Visibility:** `public`
- **Line Numbers:** 103–122
- **Purpose:** Checks `$_SERVER['REMOTE_ADDR']` against IP whitelists and private IP ranges (`127.0.0.1`, `::1`, `172.x.x.x`, `192.168.x.x`, `10.x.x.x`) to bypass verification requests when running on local development Docker or intranet environments.

#### External Communication Details
- **Target URL:** `https://www.portotheme.com/envato/verify_purchase_new.php`
- **Base URL:** `https://www.portotheme.com`
- **Endpoint:** `/envato/verify_purchase_new.php`
- **HTTP Method:** `GET`
- **User-Agent:** `PORTO-PURCHASE-VERIFY`
- **Query Parameters Sent:**
  - `item`: Hardcoded Theme Envato Item ID (`9725864` for Magento 2 Porto)
  - `version`: `m2`
  - `code`: User-submitted purchase code
  - `domain`: Extracted store base domain (derived from `web/unsecure/base_url`)
  - `act`: Action type (`add` or `remove`)
- **Expected Response Format:** JSON object  
  - Success: `{"result": 1}`  
  - Failure: `{"result": 0}` or `{"result": 2, "message": "Reason..."}`
- **Why Request Exists:** Tracks active store domain installations and validates Envato purchase licensing.

#### Related Configuration
- **Admin Section:** Stores -> Configuration -> Porto - Settings Panel -> Activate Theme (`porto_license`)
- **Config Paths:**
  - `porto_license/general/purchase_code`
  - `porto_license/general/purchase_code_confirm`
  - `web/unsecure/base_url`

#### Security Impact
Transmits domain identity and license keys externally over TLS. If the remote endpoint is compromised, custom response strings (`$result['message']`) are passed directly into Magento's message manager UI (`$this->_messageManager->addWarning(__($result['message']))`).

#### Business Purpose
Enforces theme license compliance, prevents unverified site duplication, and registers active domain deployments.

---

### Finding 2: System Configuration Observer (SavePortoLicense)

#### Summary
Observes Magento system configuration saves for section `porto_license`. When an administrator updates or saves the license field, this observer invokes `checkPurchaseCode(true)` to trigger remote domain reporting and license confirmation.

#### File Location
- **File Path:** `app/code/Smartwave/Porto/Observer/SavePortoLicense.php`
- **Module:** `Smartwave_Porto`
- **Namespace:** `Smartwave\Porto\Observer`
- **Class Name:** `SavePortoLicense` (implements `\Magento\Framework\Event\ObserverInterface`)

#### Function 2.1: `execute`
- **Method Visibility:** `public`
- **Line Numbers:** 40–47
- **Purpose:** Executes activation check logic when the admin saves the `porto_license` configuration section.
- **Execution Flow:**
  - **Trigger Event:** `admin_system_config_changed_section_porto_license` declared in `etc/adminhtml/events.xml`
  - **Child Functions:** `Smartwave\Porto\Helper\Data::checkPurchaseCode(true)`
  - **Parent Event Dispatcher:** `Magento\Config\Model\Config::save()`

#### Related Configuration & XML
- **Event File:** `app/code/Smartwave/Porto/etc/adminhtml/events.xml`
  ```xml
  <event name="admin_system_config_changed_section_porto_license">
      <observer name="porto_license" instance="Smartwave\Porto\Observer\SavePortoLicense"/>
  </event>
  ```

#### Security & Business Impact
Serves as the entry point hook connecting backend configuration changes directly to the remote tracking server cURL routine.

---

### Finding 3: Admin UI Purchase Code Masking Script (jsinit.phtml)

#### Summary
Provides frontend administrative UI enhancements for the Porto license tab by masking the stored purchase code in the input field while ensuring the raw code is transmitted upon form submit.

#### File Location
- **File Path:** `app/code/Smartwave/Porto/view/adminhtml/templates/system/config/jsinit.phtml`
- **Module:** `Smartwave_Porto`

#### Execution Flow & Purpose
- **Trigger:** Rendered on `adminhtml_system_config_edit` layout when viewing system configuration.
- **Mechanism:** JavaScript (RequireJS jQuery module) masks characters 1–23 of the element `#porto_license_general_purchase_code` with `*` characters to hide license strings from screen captures or unauthorized admin viewers. Upon clicking `#save`, unmasks the code prior to form postback.

---

## 3. Admin Feed Notification External Communications

### Finding 4: Smartwave Admin Feed RSS Sync (Core Feed Model)

#### Summary
`Smartwave\Core\Model\Feed` extends Magento's standard administrative notification system (`Magento\AdminNotification\Model\Feed`) to pull theme update notices and news from Smartwave's remote RSS feed into the Magento Admin notification bell icon.

#### File Location
- **File Path:** `app/code/Smartwave/Core/Model/Feed.php`
- **Module:** `Smartwave_Core`
- **Namespace:** `Smartwave\Core\Model`
- **Class Name:** `Feed` (extends `\Magento\AdminNotification\Model\Feed`)

#### Function Details
- **`getFeedUrl()`** (Lines 9–16): Returns `http://www.portotheme.com/envato/porto2_notifications.rss` or `https://www.portotheme.com/envato/porto2_notifications.rss` based on store SSL flags.
- **`getLastUpdate()` & `setLastUpdate()`** (Lines 18–27): Controls feed sync caching using cache key `smartwave_notifications_lastcheck`.

#### External Communication Details
- **Target URL:** `http(s)://www.portotheme.com/envato/porto2_notifications.rss`
- **HTTP Method:** `GET`
- **Purpose:** Fetches remote RSS XML containing announcement headlines and updates for display in Magento Admin panel.

---

## 4. Third-Party External Network Communications

### Finding 5: Social Feeds Facebook Graph Integration (Socialfeeds Helper)

#### Summary
`Smartwave\Socialfeeds\Helper\Data` provides custom cURL helper functions for fetching external widgets and social media follower data.

#### File Location
- **File Path:** `app/code/Smartwave/Socialfeeds/Helper/Data.php`
- **Module:** `Smartwave_Socialfeeds`

#### Function Details & External Communication
- **`file_get_contents_curl($url, $useragent)`** (Lines 22–35): Wrapper around PHP cURL with disabled SSL peer verification (`CURLOPT_SSL_VERIFYPEER = 0`).
- **`fetch_fb_fans($fb_id, $limit)`** (Lines 49–109): Requests `https://www.facebook.com/plugins/likebox.php?href=https://www.facebook.com/{$fb_id}&connections={$limit}`.

---

### Finding 6: Social Feeds Flickr REST API Integration (flickrphotos.phtml)

#### Summary
Frontend template executing external HTTP calls via cURL helper to query Flickr REST web services.

#### File Location
- **File Path:** `app/code/Smartwave/Socialfeeds/view/frontend/templates/flickrphotos.phtml`
- **Module:** `Smartwave_Socialfeeds`
- **External Endpoints:**
  - `https://api.flickr.com/services/rest/?method=flickr.photosets.getPhotos`
  - `https://api.flickr.com/services/rest/?method=flickr.photos.getSizes`
  - `https://api.flickr.com/services/rest/?method=flickr.photos.getInfo`

---

## 5. Configuration & XML Dependency Map

| Configuration File | Scope | Purpose / Key Mapping |
| :--- | :--- | :--- |
| `app/code/Smartwave/Porto/etc/adminhtml/system.xml` | Admin System Config | Defines section `porto_license` and input fields `purchase_code` & `purchase_code_confirm`. |
| `app/code/Smartwave/Porto/etc/adminhtml/events.xml` | Admin Event Observer | Binds event `admin_system_config_changed_section_porto_license` to observer `SavePortoLicense`. |
| `app/code/Smartwave/Porto/etc/adminhtml/routes.xml` | Admin Routing | Maps admin backend route `porto` to controller namespace `Smartwave\Porto\Controller\Adminhtml`. |
| `app/code/Smartwave/Porto/etc/di.xml` | Dependency Injection | Configures object manager preferences and block/model dependencies across Porto features. |

---

## 6. Summary Table of External Communications

| Module | Source File | Function / Location | Remote Endpoint URL | Request Method | Payload / Transmitted Data |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Smartwave_Porto`** | `Helper/Data.php` | `curlPurchaseCode()` (L84-102) | `https://www.portotheme.com/envato/verify_purchase_new.php` | `GET` | `item=9725864`, `version=m2`, `code`, `domain`, `act` |
| **`Smartwave_Core`** | `Model/Feed.php` | `getFeedUrl()` (L9-16) | `http(s)://www.portotheme.com/envato/porto2_notifications.rss` | `GET` | None (RSS feed fetch) |
| **`Smartwave_Socialfeeds`** | `Helper/Data.php` | `fetch_fb_fans()` (L49-109) | `https://www.facebook.com/plugins/likebox.php` | `GET` | Facebook Page ID, Connection limit |
| **`Smartwave_Socialfeeds`** | `templates/flickrphotos.phtml` | Inline template (L9-43) | `https://api.flickr.com/services/rest/` | `GET` | Flickr API Key, Photoset ID, Photo ID |

---

### Audit Sign-off & Verification Notes
- **Code Modifications:** None made during this audit.
- **Trace Completion:** 100% of external communications, domain tracking points, and purchase code verification flows within the `Smartwave` vendor directory have been identified, verified, and mapped.
