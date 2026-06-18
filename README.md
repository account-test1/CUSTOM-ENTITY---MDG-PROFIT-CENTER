# CUSTOM-ENTITY---MDG-PROFIT-CENTER
CUSTOM ENTITY - MDG PROFIT CENTER
<img width="1698" height="816" alt="image" src="https://github.com/user-attachments/assets/d9647841-5af8-4dd7-a7ac-a3b38865d137" />
@EndUserText.label: 'Custom Entity for MDG Profit Center'
@ObjectModel.query.implementedBy: 'ABAP:ZCL_MDG_PCWF'
@VDM.viewType: #CONSUMPTION
@Search.searchable: true
@UI: {
    headerInfo: { typeName: 'Assign Missing Company Codes to PC',
                  typeNamePlural: 'Assign Missing Company Codes to PC'
                          } }
define root custom entity ZMDGF_PCWF
{
      @UI.facet: [{
                id     : 'Profit_Center',
                type   : #IDENTIFICATION_REFERENCE,
                purpose: #STANDARD,
                label  : 'Assign Missing Company Codes to PC',
                position: 10
              }]

      @Consumption.filter:{ mandatory: true, selectionType: #SINGLE }
      @EndUserText.label      : 'Edition'
      @Search.defaultSearchElement: true
      @UI      : {    lineItem    : [{ position: 10 ,
                        type      : #FOR_ACTION,
                        dataAction: 'Submit',
                        label: 'Submit',
                        invocationGrouping: #CHANGE_SET }],
                identification: [{ position: 10,
                 importance: #HIGH }]}
      @Consumption.valueHelpDefinition:  [ { entity: { name: 'I_MDGovChangeRequestEditionTxt', element: 'MDGovEdition'}}]
      @UI.selectionField: [{ position: 30   }]
  key EDITION  : usmd_edition;

      @UI      : {    lineItem      : [{ position: 20 }],
                      identification: [{ position: 20,
                       importance: #HIGH }],
                       selectionField: [{ position: 20 }] }
      @Consumption.filter:{ mandatory: true, selectionType: #SINGLE }
      @Consumption.valueHelpDefinition:  [ { entity: { name: 'I_ControllingAreaStdVH', element: 'ControllingArea'}}]
      @EndUserText.label      : 'Controlling Area'
      @Search.defaultSearchElement: true
  key COAREA   : kokrs;

      @Consumption.filter:{ mandatory: true }
      @UI      : { lineItem      : [{ position: 30 }],
                      identification: [{ position: 30,
                       importance: #HIGH }],
                       selectionField: [{ position: 30 }] }
      @EndUserText.label: 'Profit Center'
      @Consumption.valueHelpDefinition:  [ { entity: { name: 'I_ProfitCenterVH', element: 'ProfitCenter'}, useForValidation : true }]
  key PCTR     : prctr;

     @EndUserText.label      : 'CR Log'
  key CRNUMBER : char256;
}
*******************************************BEHAVIOR DEFINITION*******************************************************
unmanaged implementation in class zbp_mdgf_pcwf unique;
strict;
define behavior for ZMDGF_PCWF alias PCWFdata
lock master
authorization master ( instance )
{
  action Submit;

}
***************************************************************************************************************
****************************************************BEHAVIOR POOL CLASS********************************************************************
CLASS lhc_zmdgf_pcwf DEFINITION INHERITING FROM cl_abap_behavior_handler.

  CLASS-DATA: ls_data TYPE zfis_mdg_pcwf.

  PRIVATE SECTION.

    METHODS get_instance_authorizations FOR INSTANCE AUTHORIZATION
      IMPORTING keys REQUEST requested_authorizations FOR pcwfdata RESULT result.

    METHODS read FOR READ
      IMPORTING keys FOR READ pcwfdata RESULT result.

    METHODS lock FOR LOCK
      IMPORTING keys FOR LOCK pcwfdata.

    METHODS submit FOR MODIFY
      IMPORTING keys FOR ACTION pcwfdata~submit.

ENDCLASS.

CLASS lhc_zmdgf_pcwf IMPLEMENTATION.

  METHOD get_instance_authorizations.
  ENDMETHOD.

  METHOD read.
  ENDMETHOD.

  METHOD lock.
  ENDMETHOD.

  METHOD submit.

    DATA : lt_data    TYPE TABLE OF zfis_mdg_pcwf,
           ls_data    TYPE zfis_mdg_pcwf,
           ch_filter  TYPE zfit_mdg_pcwf,
           lv_edition TYPE usmd_edition,
           ch_message TYPE usmd_t_message.
    CONSTANTS: lc_emessage TYPE symsgv VALUE 'No Authorization for modifying PC with Comp Code'.

*Authority check for Create: Change Request
    AUTHORITY-CHECK OBJECT 'ZCRCREATE'
    ID 'ACTVT' FIELD  '01'.
    IF sy-subrc IS INITIAL.
      DATA(lv_auth) = abap_true.
    ENDIF.

    IF lv_auth = abap_true.
      ch_filter = CORRESPONDING #( keys ).
      LOOP AT keys ASSIGNING FIELD-SYMBOL(<fs_keys>).
        ls_data-coarea = <fs_keys>-coarea.
        ls_data-pctr = <fs_keys>-pctr.
        ls_data-edition = <fs_keys>-edition.
        APPEND ls_data TO lt_data.
        CLEAR ls_data.
      ENDLOOP.

      DATA(ls_edi) = lt_data[ 1 ].
      IF ls_edi-edition IS NOT INITIAL.
        lv_edition = ls_edi-edition.
      ENDIF.
      ls_data =  lhc_zmdgf_pcwf=>ls_data.

      CALL FUNCTION 'ZFI_MDGF_CR_SUBMIT_JOB' DESTINATION 'NONE'
        EXPORTING
          im_edi     = lv_edition
        CHANGING
          ch_filter  = ch_filter
          ch_message = ch_message.

      LOOP AT ch_filter ASSIGNING FIELD-SYMBOL(<lfs_entity>).
        IF <lfs_entity>-cr_log IS NOT INITIAL.
          APPEND VALUE #(
          %msg = new_message_with_text(
            text = <lfs_entity>-cr_log
            severity = if_abap_behv_message=>severity-information
          )
          %global = if_abap_behv=>mk-on
        ) TO reported-pcwfdata.
        ENDIF.
      ENDLOOP.

      LOOP AT ch_message ASSIGNING FIELD-SYMBOL(<lfs_message>).
        APPEND VALUE #(
        %msg = new_message(
          id = <lfs_message>-msgid
      number = <lfs_message>-msgno
    severity = if_abap_behv_message=>severity-information
          v1 = <lfs_message>-msgv1
          v2 = <lfs_message>-msgv2
          v3 = <lfs_message>-msgv3
          v4 = <lfs_message>-msgv4
        )
        %global = if_abap_behv=>mk-on
      ) TO reported-pcwfdata.
      ENDLOOP.

    ELSE.
      APPEND VALUE #(
         %msg = new_message_with_text(
           text = lc_emessage
           severity = if_abap_behv_message=>severity-error
         )
         %global = if_abap_behv=>mk-on
       ) TO reported-pcwfdata.

    ENDIF.
  ENDMETHOD.

ENDCLASS.

CLASS lsc_zmdgf_pcwf DEFINITION INHERITING FROM cl_abap_behavior_saver.
  PUBLIC SECTION.
  PROTECTED SECTION.
    METHODS save REDEFINITION.
ENDCLASS.

CLASS lsc_zmdgf_pcwf IMPLEMENTATION.
  METHOD save.
  ENDMETHOD.
ENDCLASS.
***********************************************************************************************************************
*************************************CUSTOM ENTITY CLASS******************************************************************
CLASS zcl_mdg_pcwf DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC .

  PUBLIC SECTION.

    INTERFACES if_rap_query_provider .

    TYPES:
         ty_output TYPE STANDARD TABLE OF zmdgf_pcwf .

    METHODS get_data
      IMPORTING
        !it_filter TYPE if_rap_query_filter=>tt_name_range_pairs
      EXPORTING
        !et_output TYPE ty_output
      EXCEPTIONS
        no_authorisation
        no_values .
  PROTECTED SECTION.
  PRIVATE SECTION.
ENDCLASS.

CLASS ZCL_MDG_PCWF IMPLEMENTATION.

  METHOD if_rap_query_provider~select.

    DATA: lt_out_data         TYPE STANDARD TABLE OF zmdgf_pcwf.
* Must to Handle paging for how many records to display, if not it causes dump.
    DATA(lv_offset) = io_request->get_paging( )->get_offset( ).
    DATA(lv_page_size) = io_request->get_paging( )->get_page_size( ).
* Filters
    TRY.
        DATA(lt_filter) = io_request->get_filter( )->get_as_ranges( ).
      CATCH cx_rap_query_filter_no_range.
        RETURN.
    ENDTRY.
*Get data
    IF io_request->is_data_requested(  ).
      CALL METHOD get_data
        EXPORTING
          it_filter = lt_filter
        IMPORTING
          et_output = lt_out_data
        EXCEPTIONS
          no_values = 2
          OTHERS    = 3.
      IF sy-subrc  <> 0.
        CASE sy-subrc.
          WHEN 2.
            RAISE EXCEPTION NEW lx_rap_query_provider( textid = VALUE #( msgid = 'ZFSE_00064167' msgno = '004' ) ).
          WHEN OTHERS.
            RAISE EXCEPTION NEW lx_rap_query_provider( textid = VALUE #( msgid = 'ZFSE_00064167' msgno = '004' ) ).
        ENDCASE.
      ENDIF.
    ENDIF.

**Paging
    DATA(lv_init) = lv_offset + 1.
    DATA(lv_limit) = lv_offset + lv_page_size.

    IF lines( lt_out_data ) > lv_page_size.
      DATA(lt_copy) = lt_out_data.
      CLEAR lt_out_data.
      LOOP AT lt_copy ASSIGNING FIELD-SYMBOL(<ls_copy>) FROM lv_init TO lv_limit.
        APPEND INITIAL LINE TO lt_out_data ASSIGNING FIELD-SYMBOL(<fs_data>).
        <fs_data> = CORRESPONDING #( <ls_copy> ).
      ENDLOOP.
    ENDIF.
    io_response->set_total_number_of_records( lines( lt_out_data ) ).
    io_response->set_data( lt_out_data ).
  ENDMETHOD.

  METHOD get_data.

    TYPES: BEGIN OF ty_pctr,
             coarea TYPE kokrs,
             pctr   TYPE prctr,
           END OF ty_pctr.

    DATA: lo_model       TYPE REF TO if_usmd_model_ext,
          lo_gov_api     TYPE REF TO if_usmd_gov_api,
          lt_message     TYPE usmd_t_message,
          lt_message_tmp TYPE usmd_t_message,
          lr_t_pctr      TYPE REF TO data,
          lt_pctr        TYPE TABLE OF ty_pctr,
          ls_pctr        TYPE ty_pctr,
          lt_sel         TYPE usmd_ts_sel,
          lt_edit        TYPE usmd_ts_sel.

    FIELD-SYMBOLS: <ls_data>   TYPE any,
                   <lv_coarea> TYPE data,
                   <lv_pctr>   TYPE data,
                   <lt_pctr>   TYPE ANY TABLE.

* Constants
    CONSTANTS: lc_0g      TYPE usmd_model VALUE '0G',
               lc_coarea  TYPE char6 VALUE 'COAREA',
               lc_pctr    TYPE char4 VALUE 'PCTR',
               lc_edition TYPE usmd_edition VALUE 'EDITION',
               lc_fpctr   TYPE usmd_fieldname VALUE 'PCTR',
               lc_fkattr  TYPE usmd_struct VALUE 'KATTR'.

*Create an instance of the governance API.
    TRY.
        lo_gov_api = cl_usmd_gov_api=>get_instance( iv_model_name = lc_0g ).
      CATCH cx_usmd_gov_api.
        lt_message_tmp = lo_gov_api->get_messages( ).
        APPEND LINES OF lt_message_tmp TO lt_message.
    ENDTRY.

* Get Instance for the Data model
    cl_usmd_model_ext=>get_instance( EXPORTING i_usmd_model = lc_0g
    IMPORTING eo_instance = lo_model ).

* Read object list of Change Request and get the data
    LOOP AT it_filter REFERENCE INTO DATA(lr_filter).
      LOOP AT lr_filter->range ASSIGNING FIELD-SYMBOL(<lfs_range>).
        IF lr_filter->name = lc_coarea .
          INSERT VALUE #( fieldname = lr_filter->name sign = <lfs_range>-sign option = <lfs_range>-option low =  <lfs_range>-low ) INTO TABLE lt_sel.
        ENDIF.
        IF lr_filter->name = lc_pctr.
          INSERT VALUE #( fieldname = lr_filter->name sign = <lfs_range>-sign option = <lfs_range>-option low =  <lfs_range>-low  ) INTO TABLE lt_sel .
        ENDIF.
        IF lr_filter->name = lc_edition.
          INSERT VALUE #( fieldname = lr_filter->name sign = <lfs_range>-sign option = <lfs_range>-option low =  <lfs_range>-low  ) INTO TABLE lt_edit .
        ENDIF.
      ENDLOOP.
    ENDLOOP.
    CALL METHOD lo_model->create_data_reference
      EXPORTING
        i_fieldname = lc_fpctr
        i_struct    = lc_fkattr
      IMPORTING
        er_data     = lr_t_pctr
        et_message  = lt_message.
    ASSIGN lr_t_pctr->* TO <lt_pctr>.
*Read main change Request data for PCTR entity
    CALL METHOD lo_model->read_char_value
      EXPORTING
        i_fieldname = lc_fpctr
        it_sel      = lt_sel
      IMPORTING
        et_data     = <lt_pctr>.
    LOOP AT <lt_pctr> ASSIGNING <ls_data>.
      ASSIGN COMPONENT lc_coarea OF STRUCTURE <ls_data> TO <lv_coarea>.
      ASSIGN COMPONENT lc_pctr OF STRUCTURE <ls_data> TO <lv_pctr>.
      IF <lv_coarea> IS ASSIGNED AND <lv_pctr> IS ASSIGNED.
        CLEAR ls_pctr.
        ls_pctr-coarea = <lv_coarea>.
        ls_pctr-pctr = <lv_pctr>.
        APPEND ls_pctr TO lt_pctr.
      ENDIF.
    ENDLOOP.

    IF NOT lt_pctr IS INITIAL.
      SORT lt_pctr BY coarea pctr.
      DELETE ADJACENT DUPLICATES FROM lt_pctr COMPARING coarea pctr.
      et_output = CORRESPONDING #(  BASE ( et_output ) lt_pctr ).
      LOOP AT et_output ASSIGNING FIELD-SYMBOL(<lfs_output>).
        DATA(ls_edit) = lt_edit[ 1 ].
        IF ls_edit-low IS NOT INITIAL.
          <lfs_output>-edition = ls_edit-low.
        ENDIF.
      ENDLOOP.
    ENDIF.
  ENDMETHOD.
ENDCLASS.
