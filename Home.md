# default_book_physical_appointment_final-function
First of all suppress the voice and gives instruction text and make bot_is_typing_status:"true" wit loading a gif.Then the bot checks all the pre-necessary variables i.e. ('patient_details' in locals()","'appointment_date_selected' in locals()","'selected_doctor' in locals()","'standard_product_settings' in globals()","'appointment_time_selected' in locals()" )in locals to set appointment details variables which basically are appointment_id,lead_id,cityId etc. Checking the same variables as checked above and also checking  <globals()['standard_product_settings']['physical_consultation']['lead_confirmation']['lead']=='no'"><doubt> then bot confirms the appointment with an intruction text and set appointment_booked=true.Update path parameters and pathway,pathway_name Check if appointment details are in locals and <globals()['standard_product_settings']['physical_consultation']['lead_confirmation']/['lead']=='no'"><doubt> , then give appointment data list and give photo if the photourl is not '' or '-' else give avatars for doctors. If <globals()['standard_product_settings']['physical_consultation']['lead_confirmation']['lead']=='yes'"><doubt>, then give appointment data list and give photo if the photourl is not '' or '-' else give avatars for doctors. <<line 76 to line 100 check>> whether it is yes or no it just updates appointment2 push in the details of the booking in the data base but before that check if appointment is booked or confirmation is given by standard_product_settings. Then make an analytics checkpoint updating generic_appoint_booked= yes if (lead confirmation is no) else set it no and updating generic_lead_generated= yes if (lead confirmation is Yes) else set it no <<149 to 165, 182 to 202 >> False Conditions <<167 checks if case sheet in locals() the make a put query for dynamodb>> Move back to current function <doubt -> which one is current function> and call default_send_email_function if appointment_booked is in locals and is true and (confirmation mail sent to hospital or patient)==yes.  
default_appointment_category_menu-function
check appt_intent_function=='yes' and in locals then updated call pathways <<line 11 whats that !>> and call_pathway-function.
If online consultation is enabled or tld not in globals then <"node": "node-default_book_appt_show_options"><doubt>. if not then set clear_temp_vars": "True" then <"node": "node-default_book_appt_show_options_without_oc">
 
### Default_find_location_function-
Analytics tag for find location, If location or account present delete past location, find the list of specialists from citadel by checking citadel results, checking if praktice specialists list present in globals then use current function. If we don't know the location of hospitals from past we ask for it, and book slot if they enter the hospital. if that hospital is present in locals, then its analytics tag with location_given is yes, use respective analytics tags and conditions for knows hospital location and get it through GPS. if(eval(knows_hospital location)) works then find user live location. If it does not satisfies the case then again ask for the location.

### default_analyze_medical_reports-function
in questions set pathways parameters to empty dictionary if pathways are in locals, update pathway parameters as reports are not analysed. Set pathway with the praktice account. Set pathway_name to response[pathway] if response in locals and also if status is in response then send response['payload'] node.

### Default_aster_final_response-functions
Make an analytics update setting iframe_closed=yes. Clear_temp_vars=True and set Node='Node-default_end_conversation'

### default_check_insurance_applicability-function
It checks applicability of the insuranceprovided. If show insurance in globals()['standard product settings '] then we have to update the parameter and set iinsurance is applicable. If the global variable is no then we have insurance applicable as no. If the insurance is not in standard product settings the insurance is still not applicable. And if the praktice account is in global then we set the parameters as path way para meters and pathway name as root pathway.

### default_aster_book_appointment_redirect

Make slottime=default_aster_book_appointment_redirect.split('~')[1] and appDateSlash=default_aster_book_appointment_redirect('~')[0] if default_aster_book_appointment_redirect is in locals. set appt_url as given if appoint date and selected_doctors are in locals and log the value of appt_url. Disappering intruction window with a message and load appoint window in html.

### default_doctor_sorting-function

Set current_function as default_doctor_sorting-function and call default_sorting_scores-function.
Update available docs by checkinng through sql_oc_doctors_info if they have their available_value=='yes' and similarly update not available docs.
Then sort the respective data on the basis of praktice_skore(docs more details about sorted is here https://www.geeksforgeeks.org/sorted-function-python/)
Update sql_oc_doctors_info=available_docs+not_available_docs and also log available_docs+not_available_docs. remove this function from the Current_functions, set last_function and index <doubt indirect reference??>

### default_append_healthcheck_info-function

Get healthcheck_info_data,health_checkup_category_data by making respective sql queries for health_checkup_category_data we join the table by healthcheck_info_data with available hcs , log available_hcs values.
Then do nested looping  health_checkup_info_data, hc in display_health_checkups_list if str(data['HealthCheckId'])==str(hc['HealthCheckId'])]" then Update (display more info) with package description_data. similarly do nested looping  health_checkup_info_data, hc in display_health_checkups_list if str(data['HealthCheckId'])==str(hc['HealthCheckId'])]" then Update (tags) with []. This function updates health_checkup information in the extension. Then similarly we remove this function from the Current_functions, set last_function and index <doubt indirect reference??>

### default_change_location-function

Delete 'location','city_selected','doctors_count' from pathway parameters <<Doubt why is formula called such that output comes out to be list althoug it is not fed into anything>> and delete 'default_change_speciality','mappingsv2','cities','speciality_ids','available_cities','selected_city','loop_breaker3','loop_breaker' from locals()
If pathway_params not in local then updtate pathway_params={} ,If praktice_account not in locals then updtate pathway_params=global pathway_parameters, set pathway_name to root_pathway then update the pathway. 

### default_change_doctor-function
Similar to above

### default_send_internal_email-function
Check request status in pathwayparams and request_status is booked then set template_type = book_appt_internal_type. <<repeated>> If internal email to hospital is yes then make a minion api query for param_vars which consist of basic details of patient and hospital<<repeated>>. Set response= <Doubt json.load... elthdecoder>> Then we remove this function from the Current_functions, set last_function and index <doubt indirect reference??>











