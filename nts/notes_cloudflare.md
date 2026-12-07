##### Core WAF Components & Ruleset Engine Objects

-   **Rulesets (`cloudflare_ruleset`)**:
    * Phase Entry Point Rulesets (`kind: "zone"`, `kind: "root"`)
    * Custom Rulesets (`kind: "custom"`)
    * Managed Rulesets (`kind: "managed"`)


-   **Phases**:
    * `http_request_firewall_custom`
    * `http_request_firewall_managed`
    * `http_response_firewall_managed`
    * `http_ratelimit`


-   **Rules**:
    * Custom Rules
    * Managed Rules
    * Rate Limiting Rules
    * WAF Exceptions (Skip rules)
    * Execute Rules


-   **Cloudflare Managed Rulesets**:
    * Cloudflare Managed Ruleset
    * Cloudflare OWASP Core Ruleset
    * Cloudflare Free Managed Ruleset
    * Cloudflare Exposed Credentials Check Managed Ruleset (deprecated)
    * Cloudflare Sensitive Data Detection


-   **Rule Configuration & Sub-Objects**:
    * Expressions (Rules language)
    * Actions (`block`, `challenge`, `managed_challenge`, `js_challenge`, `log`, `skip`, `execute`, `score`)
    * Action Parameters (`action_parameters`)
    * Overrides (`overrides`: ruleset-level, tag/category-level, rule-level)
    * Rate Limit Parameters (`ratelimit`)
    * Exposed Credential Check (`exposed_credential_check`)
    * Payload Logging / Matched Data (`matched_data` public key)
    * Logging Configuration (`logging`)
    * Rule Position (`position`)
    * Rule Tags / Categories


##### Supporting List & Legacy WAF Objects

-   **Lists**:
    * IP Lists
    * Custom Lists
    * Managed IP Lists
    * Bulk Redirect Lists


-   **Legacy Firewall & WAF Objects (Deprecated)**:
    * Legacy Firewall Rules (`cloudflare_firewall_rule`)
    * Filters (`cloudflare_filter`)
    * Legacy WAF Packages (`cloudflare_waf_package`)
    * Legacy WAF Groups (`cloudflare_waf_group`)
    * Legacy WAF Rules (`cloudflare_waf_rule`)
    * Legacy Rate Limiting (`cloudflare_rate_limit`)
    * IP Access Rules (`cloudflare_access_rule`)
    * Zone Lockdown (`cloudflare_zone_lockdown`)
    * User Agent Blocking (`cloudflare_user_agent_blocking_rule`)