# CSHARP CUSTOM ACTION API CALLS

This is an example on how to call cloud custom action apis.

The action in cloud is available in the project and it's used to allow inserting data logger into freshtrack database.

The custom action is the following:

In cloud, all custom actions have a JSONB paameter, called p_input.

Inside the action, p_input data can be used to perform various operations, suh as the following:

_`CREATE OR REPLACE FUNCTION fts_action_insert_logger(`_
    _`p_input JSONB`_
_`)`_
_`RETURNS JSONB`_

_`LANGUAGE PLPGSQL`_
_`PARALLEL UNSAFE`_
_`VOLATILE`_

_`AS $BODY$`_

_`DECLARE`_
    _`_record JSONB;`_

_`BEGIN`_
    _`RAISE NOTICE 'INSERTING LOGGER: %', p_input;`_

	_`INSERT INTO logger (ref_logger_id, ref_track_id, company, fresh_track_link, fresh_track_link_type)`_
    _`VALUES (p_input->>'ref_logger_id', p_input->>'ref_track_id', p_input->>'company',  p_input->>'freshtrack_link',  p_input->>'freshtrack_link_type')`_
    _`RETURNING to_jsonb(logger.*) INTO _record;`_

    _`RETURN fts_sys_build_result(fts_sys_result_data('record', _record));`_
_`END; $BODY$;`_

In order to use the API, you will need to specify in the .env the following:

`FTS_CLOUD_API_ENDPOINT_URL=https://demo.freshtrack.com/ `
`FTS_CLOUD_API_USER_EMAIL=your user email `
`FTS_CLOUD_API_USER_PASSWORD your user pass`