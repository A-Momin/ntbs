### list out all WAF related Akamai Object without any details

-   **Core Security Configuration & Hierarchy Objects**:

    * Security Configuration (`akamai_appsec_configuration`)
    * Configuration Version (`akamai_appsec_configuration_version`)
    * Selected Hostnames (`akamai_appsec_selected_hostnames`)
    * Failover Hostnames
    * Match Targets (`akamai_appsec_match_target`, `akamai_appsec_match_target_sequence`)
    * Security Policies (`akamai_appsec_security_policy`)
    * Security Policy Protections (`akamai_appsec_security_policy_protections`)
    * Configuration Activations (`akamai_appsec_activations`)

-   **WAF Rule Engine & Inspection Objects**:

    * WAF Mode (`akamai_appsec_waf_mode`: `ASE_AUTO`, `ASE_MANUAL`, `KRS`)
    * Adaptive Security Engine (ASE) / Kona Rule Set (KRS) Managed Rules (`akamai_appsec_rule`)
    * Attack Groups (`akamai_appsec_attack_group`)
    * Rule & Attack Group Actions (`alert`, `deny`, `deny_custom_{custom_deny_id}`, `none`)
    * Rule & Attack Group Conditions and Exceptions (`akamai_appsec_rule_condition_exception`, `akamai_appsec_attack_group_condition_exception`)
    * Evaluation Mode Rules, Attack Groups & Penalty Box (`akamai_appsec_eval`, `akamai_appsec_eval_rule`, `akamai_appsec_eval_group`, `akamai_appsec_eval_penalty_box`, `akamai_appsec_eval_penalty_box_conditions`)
    * Custom Rules (`akamai_appsec_custom_rule`, `akamai_appsec_custom_rule_action`)
    * Custom Deny Actions (`akamai_appsec_custom_deny`)
    * Penalty Box & Penalty Box Conditions (`akamai_appsec_penalty_box`, `akamai_appsec_penalty_box_conditions`)
    * Tuning Recommendations (`akamai_appsec_waf_rules_recommendation`)
    * Evasive Path Match & URL Evasion Defense (`akamai_appsec_advanced_settings_evasive_path_match`)
    * Request Body Size Inspection Limit (`akamai_appsec_advanced_settings_request_body`)
    * Pragma Header Settings (`akamai_appsec_advanced_settings_pragma_header`)
    * Prefetch Requests (`akamai_appsec_advanced_settings_prefetch`)

-   **Access Control, Rate Limiting & Threat Protection Objects**:

    * Network Lists (`akamai_networklist_network_list`: IP, Geo)
    * IP/Geo Firewall (`akamai_appsec_ip_geo`)
    * Bypass Network Lists (`akamai_appsec_bypass_network_lists`)
    * Rate Policies & Rate Policy Actions (`akamai_appsec_rate_policy`, `akamai_appsec_rate_policy_action`)
    * Slow POST Protection (`akamai_appsec_slow_post`, `akamai_appsec_slowpost_protection`)
    * Reputation Profiles & Actions (`akamai_appsec_reputation_profile`, `akamai_appsec_reputation_profile_action`, `akamai_appsec_reputation_profile_analysis`)
    * Malware Policies & Actions (`akamai_appsec_malware_policy`, `akamai_appsec_malware_policy_action`)
    * URL Protection Policies & Actions (`akamai_appsec_url_protection_policy`, `akamai_appsec_url_protection_action`)
    * API Definitions & Endpoint Protection (`akamai_appsec_api_request_constraints`, `akamai_appsec_api_constraints_protection`)

-   **Logging & Telemetry Objects**:

    * SIEM Settings (`akamai_appsec_siem_settings`)
    * Attack Payload Logging (`akamai_appsec_advanced_settings_attack_payload_logging`)
    * HTTP Header Logging (`akamai_appsec_advanced_settings_logging`)
    * PII Learning Settings (`akamai_appsec_advanced_settings_pii_learning`)