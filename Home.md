## About FreshTrack Cloud Custom Actions

This is an example on how to call cloud custom action from csharp.

In FreshTrack CLoud, custom actions allowing various type of task can be developed. 

In this example, we show a custom action created to allow data logger manufacturers to insert record inside our database.

All FreshTrack Cloud custom actions have a JSONB parameter, called p_input, and can return a JSONB response.

Inside the action, p_input data can be used to perform various operations:

`+CREATE OR REPLACE FUNCTION fts_action_insert_logger(+`
    `+p_input JSONB+`
`+)+`
`+RETURNS JSONB+`


In the case of our data logger, the custom action is called passing this payload:


and this payload can be used in the action as following:

    `+INSERT INTO logger (ref_logger_id, ref_track_id, company, fresh_track_link, fresh_track_link_type)+`
    `+VALUES (p_input->>'ref_logger_id', p_input->>'ref_track_id', p_input->>'company',  p_input->>'freshtrack_link',  p_input->>'freshtrack_link_type')+`
    `+RETURNING to_jsonb(logger.*) INTO _record;+`

In order to use the API, you will need to specify in the .env the following:

`FTS_CLOUD_API_ENDPOINT_URL=https://demo.freshtrack.com/ `
`FTS_CLOUD_API_USER_EMAIL=your user email `
`FTS_CLOUD_API_USER_PASSWORD your user pass`