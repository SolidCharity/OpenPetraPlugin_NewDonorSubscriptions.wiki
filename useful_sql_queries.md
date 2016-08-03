see also https://github.com/SolidCharity/OpenPetraPlugin_NewDonorSubscriptions/blob/master/sql/Gift.NewDonorSubscription.sql

Get recent contact history for new donors
==

```
select s_contact_date_d, p_contact_code_c, p_mailing_code_c, p_partner_contact_attribute.p_contact_attribute_code_c, 
p_partner_contact_attribute.p_contact_attr_detail_code_c, p_contactor_c 
from p_contact_log, p_partner_contact_attribute, p_partner_contact 
where p_partner_contact.p_contact_log_id_i = p_contact_log.p_contact_log_id_i 
AND p_partner_contact_attribute.p_contact_id_i = p_partner_contact.p_contact_log_id_i 
AND p_contact_attribute_code_c = 'BEDANKUNG' 
AND p_contact_attr_detail_code_c = 'ERSTSPENDER' 
order by s_contact_date_d 
desc limit 20;
```

Get recent new subscriptions
==

```
SELECT p_partner.p_partner_short_name_c AS DonorShortName, 
       p_subscription.p_start_date_d AS DateOfSubscriptionStart
FROM p_subscription, p_partner
WHERE p_partner.p_partner_key_n = p_subscription.p_partner_key_n
AND p_subscription.p_publication_code_c = 'OMN'
AND p_subscription.p_subscription_status_c = 'PERMANENT'
AND p_subscription.p_reason_subs_given_code_c = 'DONATION'
AND p_subscription.p_start_date_d >= '2016-05-01'
AND p_subscription.p_start_date_d <= '2016-08-01';

Get first donation of new subscribers
==
SELECT a_gift.*, 
       p_partner.p_partner_short_name_c AS DonorShortName, 
       RecipientPartner.p_partner_short_name_c AS RecipientDescription,
       p_subscription.p_start_date_d AS DateOfSubscriptionStart, 
       a_gift_batch.a_gl_effective_date_d AS DateOfFirstGift,
       a_gift_detail.a_motivation_group_code_c AS MotivationGroupCode,
       a_gift_detail.a_motivation_detail_code_c AS MotivationDetailCode
FROM p_subscription, p_partner, p_partner AS RecipientPartner, a_gift_batch, a_gift, a_gift_detail
WHERE p_partner.p_partner_key_n = p_subscription.p_partner_key_n
AND a_gift.p_donor_key_n = p_subscription.p_partner_key_n
AND p_subscription.p_publication_code_c = 'OMN'
AND p_subscription.p_subscription_status_c = 'PERMANENT'
AND p_subscription.p_reason_subs_given_code_c = 'DONATION'
AND p_subscription.p_start_date_d >= '2016-05-01'
AND p_subscription.p_start_date_d <= '2016-08-01'
AND a_gift_batch.a_ledger_number_i = a_gift.a_ledger_number_i
AND a_gift_batch.a_batch_number_i = a_gift.a_batch_number_i
AND a_gift_detail.a_ledger_number_i = a_gift.a_ledger_number_i
AND a_gift_detail.a_batch_number_i = a_gift.a_batch_number_i
AND a_gift_detail.a_gift_transaction_number_i = a_gift.a_gift_transaction_number_i
-- only use the first gift detail
AND a_gift_detail.a_detail_number_i = 1
AND a_gift_detail.p_recipient_key_n = RecipientPartner.p_partner_key_n
AND a_gift_batch.a_batch_status_c <> 'Cancelled';
```