== get recent contact history for new donors ==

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