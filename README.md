# RSB_-Stock-Adequacy-Report
Stock Adequacy Report

Service Definition
@EndUserText.label: 'Service Definition for Stock Adequacy REP'
define service ZUI_STOCK_ADEQUACY_REPORT {
  expose ZI_STOCK_ADEQUACY_REPORT;
}
************************************************************

Data Definitions

@ObjectModel.query.implementedBy: 'ABAP:ZSTOCKADEQUACYREPORT'
@EndUserText.label: 'Stock Adequacy Report'
@UI.headerInfo: {
  typeName: 'Stock Adequacy Report',
  typeNamePlural: 'Stock Adequacy Report',
  title: { type: #STANDARD, value : 'Plant'},
           description: { type: #STANDARD, value: 'ChildMaterial'}
           }

define custom entity ZI_STOCK_ADEQUACY_REPORT
  // with parameters parameter_name : parameter_type
{
      //  key key_element_name : key_element_type;
      //  element_name : element_type;

//       FGMaterialHeader
            @UI.facet          : [{ id: 'Plant',
                                   purpose: #STANDARD,
                                   type: #IDENTIFICATION_REFERENCE,
                                   position: 10,
                                   label: 'Stock Adequacy Report' }]



      @UI.selectionField : [{ position: 20 }]
      @UI                : { lineItem:[{ position: 10 }],identification:[{ position: 10 }] }
      @Consumption.valueHelpDefinition: [{ entity: { name: 'I_PlantStdVH', element: 'Plant'} }]
      @EndUserText.label : 'Plant'
      @Consumption.filter.mandatory:true
      @Consumption.filter: { selectionType : #SINGLE, multipleSelections : false }
  key Plant              : werks_d;

      @UI                : { lineItem:[{ position: 20 }],identification:[{ position: 20 }] }

      @EndUserText.label : 'Child Material'

  key ChildMaterial      : abap.char( 40 );

      @UI.selectionField : [{ position: 10 }]
      //      @UI                : { lineItem:[{ position: 420 }],identification:[{ position: 420 }] }
      @Consumption.valueHelpDefinition: [{ entity: { name: 'I_ProductPlantStdVH', element: 'Product'} }]
      @Consumption.filter: { selectionType : #RANGE}
      @EndUserText.label : 'FG Material Header'
      FGMaterialHeader   : matnr;

      @EndUserText.label : 'Date'
      @UI.selectionField : [{ position: 30 }]
//      @Consumption.filter: { selectionType : #SINGLE, multipleSelections : false }
      @Consumption.filter.mandatory:true
      inputdate          : abap.datn;

      @UI                : { lineItem:[{ position: 30 }],identification:[{ position: 30 }] }
      @EndUserText.label : 'Child Description'
      ChildDescription   : abap.char( 40 );

      @UI                : { lineItem:[{ position: 40 }],identification:[{ position: 40 }] }
      @EndUserText.label : 'VendorNo - VenderName'
      vendorNoVenderName : abap.char( 500 );

      @UI                : { lineItem:[{ position: 50 }],identification:[{ position: 50 }] }
      @EndUserText.label : 'UOM'
      UOM                : abap.unit( 3 );

      @UI                : { lineItem:[{ position: 60 }],identification:[{ position: 60 }] }
      @EndUserText.label : 'Required Quantity'
      @Semantics.quantity.unitOfMeasure: 'Uom'
      Required           : abap.quan( 13, 3 );

      @UI                : { lineItem:[{ position: 70 }],identification:[{ position: 70 }] }
      @EndUserText.label : 'Safety Stock'
      @Semantics.quantity.unitOfMeasure: 'Uom'
      SafetyStock        : abap.quan( 13, 3 );

      @UI                : { lineItem:[{ position: 80 }],identification:[{ position: 80 }] }
      @EndUserText.label : 'Unrestricted Stock'
      @Semantics.quantity.unitOfMeasure: 'Uom'
      UnrestrictedStock  : abap.quan( 13, 3 );

      @UI                : { lineItem:[{ position: 90 }],identification:[{ position: 90 }] }
      @EndUserText.label : 'Quality Stock'
      @Semantics.quantity.unitOfMeasure: 'Uom'
      QualityStock       : abap.quan( 13, 3 );

      @UI                : { lineItem:[{ position: 100 }],identification:[{ position: 100 }] }
      @EndUserText.label : 'Available Stock'
      @Semantics.quantity.unitOfMeasure: 'Uom'
      AvailableStock     : abap.quan( 13, 3 );


      @UI.lineItem       : [{ position: 110 }]
      @UI.identification : [{ position: 110 }]
//      @UI.fieldGroup     : [{ qualifier: 'One', position: 10 }]
      @EndUserText.label : '01'
      One                : abap.char(500);


      @UI.lineItem       : [{ position: 120 }]
      @UI.identification : [{ position: 120 }]
      @EndUserText.label : '02'
      Two                : abap.char(500);

      @UI.lineItem       : [{ position: 130 }]
      @UI.identification : [{ position: 130 }]
      @EndUserText.label : '03'
      Three              : abap.char(500);


      @UI.lineItem       : [{ position: 140 }]
      @UI.identification : [{ position: 140 }]
      @EndUserText.label : '04'
      Four               : abap.char(500);
      Four_crit          : abap.int4;

      @UI.lineItem       : [{ position: 150 }]
      @UI.identification : [{ position: 150 }]
      @EndUserText.label : '05'
      Five               : abap.char(500);


      @UI.lineItem       : [{ position: 160 }]
      @UI.identification : [{ position: 160 }]
      @EndUserText.label : '06'
      Six                : abap.char(500);


      @UI.lineItem       : [{ position: 170 }]
      @UI.identification : [{ position: 170 }]
      @EndUserText.label : '07'
      Seven              : abap.char(500);


      @UI.lineItem       : [{ position: 180 }]
      @UI.identification : [{ position: 180 }]
      @EndUserText.label : '08'
      Eight              : abap.char(500);


      @UI.lineItem       : [{ position: 190 }]
      @UI.identification : [{ position: 190 }]
      @EndUserText.label : '09'
      Nine               : abap.char(500);


      @UI.lineItem       : [{ position: 200 }]
      @UI.identification : [{ position: 200 }]
      @EndUserText.label : '10'
      Ten                : abap.char(500);


      @UI.lineItem       : [{ position: 210 }]
      @UI.identification : [{ position: 210 }]
      @EndUserText.label : '11'
      Eleven             : abap.char(500);


      @UI.lineItem       : [{ position: 220 }]
      @UI.identification : [{ position: 220 }]
      @EndUserText.label : '12'
      Twelve             : abap.char(500);
      Twelve_crit        : abap.int4;

      @UI.lineItem       : [{ position: 230 }]
      @UI.identification : [{ position: 230 }]
      @EndUserText.label : '13'
      Thirteen           : abap.char(500);


      @UI.lineItem       : [{ position: 240 }]
      @UI.identification : [{ position: 240 }]
      @EndUserText.label : '14'
      Fourteen           : abap.char(500);


      @UI.lineItem       : [{ position: 250 }]
      @UI.identification : [{ position: 250 }]
      @EndUserText.label : '15'
      Fifteen            : abap.char(500);



//      @UI.fieldGroup     : [{ qualifier: 'Sixteen', position: 260 }]
            @UI.lineItem       : [{ position: 260 }]
            @UI.identification : [{ position: 260 }]
            @EndUserText.label : '16'
//      @UI.facet          : [{
//         id              : 'Plant',
//         type            : #FIELDGROUP_REFERENCE,
//         label           : 'Admin info',
//         targetQualifier : 'Sixteen',
//         position        : 260 }]
      Sixteen            : abap.char(500);


      @UI.lineItem       : [{ position: 270 }]
      @UI.identification : [{ position: 270 }]
      @EndUserText.label : '17'
      Seventeen          : abap.char(500);


      @UI.lineItem       : [{ position: 280 }]
      @UI.identification : [{ position: 280}]
      @EndUserText.label : '18'
      Eighteen           : abap.char(500);


      @UI.lineItem       : [{ position: 290 }]
      @UI.identification : [{ position: 290 }]
      @EndUserText.label : '19'
      Nineteen           : abap.char(500);


      @UI.lineItem       : [{ position: 300 }]
      @UI.identification : [{ position: 300 }]
      @EndUserText.label : '20'
      Twenty             : abap.char(500);


      
      @UI.lineItem       : [{ position: 310 }]
      @UI.identification : [{ position: 310 }]
      @EndUserText.label : '21'
      Twentyone          : abap.char(500);


      @UI.lineItem       : [{ position: 320 }]
      @UI.identification : [{ position: 320 }]
      @EndUserText.label : '22'
      Twentytwo          : abap.char(500);



      @UI.lineItem       : [{ position: 330 }]
      @UI.identification : [{ position: 330 }]
      @EndUserText.label : '23'
      Twentythree        : abap.char(500);


      @UI.lineItem       : [{ position: 340 }]
      @UI.identification : [{ position: 340 }]
      @EndUserText.label : '24'
      Twentyfour         : abap.char(500);



      @UI.lineItem       : [{ position: 350 }]
      @UI.identification : [{ position: 350 }]
      @EndUserText.label : '25'
      Twentyfive         : abap.char(500);


      @UI.lineItem       : [{ position: 360 }]
      @UI.identification : [{ position: 360 }]
      @EndUserText.label : '26'
      Twentysix          : abap.char(500);


      @UI.lineItem       : [{ position: 370 }]
      @UI.identification : [{ position: 370 }]
      @EndUserText.label : '27'
      Twentyseven        : abap.char(500);


      @UI.lineItem       : [{ position: 380 }]
      @UI.identification : [{ position: 380 }]
      @EndUserText.label : '28'
      Twentyeight        : abap.char(500);


      @UI.lineItem       : [{ position: 390 }]
      @UI.identification : [{ position: 390 }]
      @EndUserText.label : '29'
      Twentynine         : abap.char(500);


      @UI.lineItem       : [{ position: 400 }]
      @UI.identification : [{ position: 400 }]
      @EndUserText.label : '30'
      Thirty             : abap.char(500);


      @UI.lineItem       : [{ position: 410 }]
      @UI.identification : [{ position: 410 }]
      @EndUserText.label : '31'
      Thirtyone          : abap.char(500);

      




}

*****************************************************************************************************

Classes 

CLASS zstockadequacyreport DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC .

  PUBLIC SECTION.

    INTERFACES if_rap_query_provider .

    TYPES : BEGIN OF ty_stock,
              fg_headermaterial TYPE matnr,
              plant             TYPE werks_d,
              childmaterial     TYPE matnr,
              childmatdesc      TYPE maktx,
              vendornoandname   TYPE string,
              uom               TYPE bstme,
              requiredqty       TYPE bstmg,
              safety_stock      TYPE bstmg,
              unrestrictedstock TYPE bstmg,
              qualitystock      TYPE bstmg,
              availablestock    TYPE bstmg,
              deliverydate      TYPE datum,
              scheduleqty       TYPE bstmg,
            END OF ty_stock.


    TYPES: BEGIN OF ty_bom_record,
             serialno          TYPE char10,                         " Serial No
             bomlevel          TYPE i,                              " BOM Level (abap.int4)
             fgmaterialheader  TYPE matnr,                          " FG Material Header
             headerdescription TYPE char40,                         " Header Description
             childmaterial     TYPE matnr,
             childdescription  TYPE maktx,
             materialtype      TYPE char4,                          " Material Type
             valuationclass    TYPE char4,                          " Valuation Class
             componentquantity TYPE p LENGTH 13 DECIMALS 0,         " Component Quantity
             uom               TYPE unit3,                          " Unit of Measure
             plant             TYPE werks_d,
             one               TYPE p LENGTH 13 DECIMALS 0,
             two               TYPE p LENGTH 13 DECIMALS 0,
             three             TYPE p LENGTH 13 DECIMALS 0,
             four              TYPE p LENGTH 13 DECIMALS 0,
             five              TYPE p LENGTH 13 DECIMALS 0,
             six               TYPE p LENGTH 13 DECIMALS 0,
             seven             TYPE p LENGTH 13 DECIMALS 0,
             eight             TYPE p LENGTH 13 DECIMALS 0,
             nine              TYPE p LENGTH 13 DECIMALS 0,
             ten               TYPE p LENGTH 13 DECIMALS 0,
             eleven            TYPE p LENGTH 13 DECIMALS 0,
             twelve            TYPE p LENGTH 13 DECIMALS 0,
             thirteen          TYPE p LENGTH 13 DECIMALS 0,
             fourteen          TYPE p LENGTH 13 DECIMALS 0,
             fifteen           TYPE p LENGTH 13 DECIMALS 0,
             sixteen           TYPE p LENGTH 13 DECIMALS 0,
             seventeen         TYPE p LENGTH 13 DECIMALS 0,
             eighteen          TYPE p LENGTH 13 DECIMALS 0,
             nineteen          TYPE p LENGTH 13 DECIMALS 0,
             twenty            TYPE p LENGTH 13 DECIMALS 0,
             twentyone         TYPE p LENGTH 13 DECIMALS 0,
             twentytwo         TYPE p LENGTH 13 DECIMALS 0,
             twentythree       TYPE p LENGTH 13 DECIMALS 0,
             twentyfour        TYPE p LENGTH 13 DECIMALS 0,
             twentyfive        TYPE p LENGTH 13 DECIMALS 0,
             twentysix         TYPE p LENGTH 13 DECIMALS 0,
             twentyseven       TYPE p LENGTH 13 DECIMALS 0,
             twentyeight       TYPE p LENGTH 13 DECIMALS 0,
             twentynine        TYPE p LENGTH 13 DECIMALS 0,
             thirty            TYPE p LENGTH 13 DECIMALS 0,
             thirtyone         TYPE p LENGTH 13 DECIMALS 0,
           END OF ty_bom_record.
  PRIVATE SECTION.

    TYPES:
      BEGIN OF ty_response,
        payload TYPE string,
        status  TYPE i,
        reason  TYPE string,
      END OF ty_response .
    TYPES:
      BEGIN OF ty_filters,
        material_filter TYPE if_rap_query_filter=>ty_name_range_pairs-range,
        plant_filter    TYPE if_rap_query_filter=>ty_name_range_pairs-range,
        month_filter    TYPE if_rap_query_filter=>ty_name_range_pairs-range,
        childmaterial_filter TYPE if_rap_query_filter=>ty_name_range_pairs-range,
      END OF ty_filters .

    METHODS read_filters
      IMPORTING
        !filters_pair TYPE if_rap_query_filter=>tt_name_range_pairs
      RETURNING
        VALUE(result) TYPE ty_filters .
ENDCLASS.



CLASS ZSTOCKADEQUACYREPORT IMPLEMENTATION.


  METHOD if_rap_query_provider~select.

    DATA : stock_details     TYPE STANDARD TABLE OF zi_stock_adequacy_report WITH DEFAULT KEY,
           stock_detail      TYPE  zi_stock_adequacy_report,
           records           TYPE STANDARD TABLE OF zi_stock_adequacy_report,
           current_date      TYPE sy-datum,
           ls_stock          TYPE ty_stock,
           lt_stock          TYPE TABLE OF ty_stock,
           serial_no         TYPE int4,
           header_bom_record TYPE  zi_bom_requirement_report,
           sort_string       TYPE char256,
           bom_record        TYPE  zi_bom_requirement_report,
           bom_records       TYPE STANDARD TABLE OF zi_bom_requirement_report.


    IF io_request->is_data_requested( ).


      DATA(top)              = io_request->get_paging( )->get_page_size( ).
      DATA(skip)             = io_request->get_paging( )->get_offset( ).
      DATA(sort_elements)    = io_request->get_sort_elements( ).

      DATA(sort_criteria) = VALUE string_table( FOR sort_element IN sort_elements
                                                  ( sort_element-element_name && COND #( WHEN sort_element-descending = abap_true
                                                                                         THEN zstockadequacyreport_c=>sort_order-descending
                                                                                         ELSE zstockadequacyreport_c=>sort_order-ascending ) ) ).
      sort_string  = COND #( WHEN sort_criteria IS INITIAL
                             THEN zstockadequacyreport_c=>default_order
                             ELSE concat_lines_of( table = sort_criteria sep = zstockadequacyreport_c=>special_character-comma_with_space ) ).



      top = COND #( WHEN top < 0
                    THEN 1
                    ELSE top ).


      TRY.

          DATA(filters_pair) = io_request->get_filter( )->get_as_ranges( ).
        CATCH  cx_sy_ref_is_initial.
        CATCH cx_rap_query_filter_no_range INTO DATA(error).
          RETURN.
      ENDTRY.

      TRY.
          DATA(filters) = read_filters( filters_pair ).
        CATCH cx_root.
      ENDTRY.


      DATA(input_date)       =  sy-datum. "VALUE #( filters-month_filter[ 1 ]-low OPTIONAL ).
      DATA(input_month)      =  input_date+4(2).
      DATA(input_year)       =  input_date+0(4).
      DATA(input_plant)      =  VALUE #( filters-plant_filter[ 1 ]-low OPTIONAL ).
      DATA(facet_childmaterial)  =  VALUE #( filters-childmaterial_filter[ 1 ]-low OPTIONAL ).
      DATA(input_material)   =  VALUE #( filters-material_filter[ 1 ]-low OPTIONAL ).


      SELECT
         _productversion~material,
         _productdescription~productdescription,
         _product~producttype,
         _productversion~plant,
         _productversion~productionversion          AS productionversion,
         _productversion~billofmaterialvariant      AS alternativebom,
         _productversion~billofmaterialvariantusage AS alternativebomusage,
         _productversion~productionversionislocked  AS productionversionlock,
         _productversion~bomcheckstatus             AS productionversionstatus,
         _bomheader~bmeng AS basequantity,
         _bomheader~bmein AS uom,
         substring( bom_table~bom_date, 7, 2 ) AS date,
         substring( bom_table~bom_date, 5, 2 ) AS month,
         substring( bom_table~bom_date, 1, 4 ) AS year
      FROM i_productionversion AS _productversion
      INNER JOIN zpp__bom_table AS bom_table
                                ON bom_table~material = _productversion~material
                               AND bom_table~plant = _productversion~plant
      LEFT OUTER JOIN i_productdescription AS _productdescription
                                               ON _productdescription~product = _productversion~material
                                              AND _productdescription~language = @sy-langu
      LEFT OUTER JOIN i_product AS _product
                                    ON _product~product = _productversion~material
          LEFT OUTER JOIN i_materialbomlink AS _materialbomlink
                                            ON _materialbomlink~billofmaterialvariant = _productversion~billofmaterialvariant
                                           AND _materialbomlink~material = _productversion~material
                                           AND _materialbomlink~plant = _productversion~plant
                                           AND _materialbomlink~billofmaterialvariantusage = _productversion~billofmaterialvariantusage
          LEFT OUTER JOIN zi_bom_header AS _bomheader ON _bomheader~stlal = _productversion~billofmaterialvariant
                                                     AND _bomheader~stlnr = _materialbomlink~billofmaterial
                                                     AND _bomheader~stlty = 'M'
        WHERE productionversionislocked <> '1'
        AND _productversion~material IN @filters-material_filter
        AND _productversion~plant = @input_plant
        INTO TABLE @DATA(bom_details).

      IF sy-subrc = 0.

        DELETE bom_details WHERE month <> input_month .
        DELETE bom_details WHERE year <> input_year.
        SORT bom_details BY material productionversion ASCENDING.
        DELETE ADJACENT DUPLICATES FROM bom_details COMPARING material plant.


        DATA :lt_stpox  TYPE TABLE OF stpox WITH EMPTY KEY,
              lt_cscmat TYPE TABLE OF cscmat.


        SELECT bom_table~material,
               bom_table~plant,
               bom_table~bom_date,
               bom_table~totalqty,
               substring( bom_table~bom_date, 7, 2 ) AS date,
               substring( bom_table~bom_date, 5, 2 ) AS month,
               substring( bom_table~bom_date, 1, 4 ) AS year
      FROM zpp__bom_table AS bom_table
      INNER JOIN @bom_details AS bom_details
                              ON bom_table~material = bom_details~material
                             AND bom_table~plant = bom_details~plant
      INTO TABLE @DATA(quantity_details).

        SORT quantity_details BY material plant bom_date ASCENDING.
        DELETE quantity_details WHERE month <> input_month .
        DELETE quantity_details WHERE year <> input_year.


        SELECT
         matnr AS material,
         bwkey AS plant,
         bklas AS valuation_class
        FROM zi_material_valuation
        WHERE bwkey = @input_plant
        INTO TABLE @DATA(material_valuation).
        IF sy-subrc = 0.
          SORT material_valuation BY material ASCENDING.
          DELETE ADJACENT DUPLICATES FROM material_valuation COMPARING material.

        ENDIF.

      ENDIF.
      LOOP AT bom_details ASSIGNING FIELD-SYMBOL(<bom_detail>).

*        DATA(header_quantity) = FILTER #( quantity_details WHERE material EQ <bom_detail>-material ).
        DATA(header_quantity) = quantity_details[].
        DELETE header_quantity WHERE material <> <bom_detail>-material .

        serial_no = serial_no + 1.

        bom_record-serialno           = serial_no.
        bom_record-bomlevel           = '1'.
        bom_record-fgmaterialheader   = <bom_detail>-material.
        bom_record-headerdescription  = <bom_detail>-productdescription.
        bom_record-materialtype       = <bom_detail>-producttype.
        bom_record-valuationclass     = VALUE #( material_valuation[ material = <bom_detail>-material ]-valuation_class OPTIONAL ).
        bom_record-componentquantity  = <bom_detail>-basequantity.
        bom_record-uom                = <bom_detail>-uom.
        bom_record-plant              = input_plant.

        bom_record-one         = VALUE #( header_quantity[ date = '01' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-two         = VALUE #( header_quantity[ date = '02' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-three       = VALUE #( header_quantity[ date = '03' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-four        = VALUE #( header_quantity[ date = '04' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-five        = VALUE #( header_quantity[ date = '05' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-six         = VALUE #( header_quantity[ date = '06' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-seven       = VALUE #( header_quantity[ date = '07' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-eight       = VALUE #( header_quantity[ date = '08' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-nine        = VALUE #( header_quantity[ date = '09' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-ten         = VALUE #( header_quantity[ date = '10' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-eleven      = VALUE #( header_quantity[ date = '11' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-twelve      = VALUE #( header_quantity[ date = '12' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-thirteen    = VALUE #( header_quantity[ date = '13' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-fourteen    = VALUE #( header_quantity[ date = '14' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-fifteen     = VALUE #( header_quantity[ date = '15' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-sixteen     = VALUE #( header_quantity[ date = '16' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-seventeen   = VALUE #( header_quantity[ date = '17' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-eighteen    = VALUE #( header_quantity[ date = '18' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-nineteen    = VALUE #( header_quantity[ date = '19' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-twenty      = VALUE #( header_quantity[ date = '20' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-twentyone   = VALUE #( header_quantity[ date = '21' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-twentytwo   = VALUE #( header_quantity[ date = '22' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-twentythree = VALUE #( header_quantity[ date = '23' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-twentyfour  = VALUE #( header_quantity[ date = '24' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-twentyfive  = VALUE #( header_quantity[ date = '25' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-twentysix   = VALUE #( header_quantity[ date = '26' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-twentyseven = VALUE #( header_quantity[ date = '27' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-twentyeight = VALUE #( header_quantity[ date = '28' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-twentynine  = VALUE #( header_quantity[ date = '29' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-thirty      = VALUE #( header_quantity[ date = '30' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.
        bom_record-thirtyone   = VALUE #( header_quantity[ date = '31' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity.

        APPEND bom_record TO bom_records.
        header_bom_record = bom_record.
        CLEAR : bom_record.

        TRY.
            CALL FUNCTION 'CS_BOM_EXPL_MAT_V2'
              EXPORTING
                capid                 = 'PP01'
                datuv                 = sy-datum
                ehndl                 = '1'
                mktls                 = 'X'
                mehrs                 = 'X'
                mtnrv                 = <bom_detail>-material
                stlal                 = <bom_detail>-alternativebom
                stlan                 = <bom_detail>-alternativebomusage
                stpst                 = 0
                svwvo                 = 'X'
                werks                 = <bom_detail>-plant
                vrsvo                 = 'X'
              TABLES
                stb                   = lt_stpox  "bom_items
                matcat                = lt_cscmat  "bom_materials
              EXCEPTIONS
                alt_not_found         = 1
                call_invalid          = 2
                material_not_found    = 3
                missing_authorization = 4
                no_bom_found          = 5
                no_plant_data         = 6
                no_suitable_bom_found = 7
                conversion_error      = 8
                OTHERS                = 9.
          CATCH cx_root.
        ENDTRY.

        DATA(lt_stpox1)  = lt_stpox[].

        LOOP AT lt_stpox ASSIGNING FIELD-SYMBOL(<bom_item>).

          serial_no = serial_no + 1.

          bom_record-serialno          = serial_no.
          bom_record-bomlevel          = <bom_item>-ttidx.
          bom_record-childmaterial     = <bom_item>-idnrk .
          bom_record-childdescription  = <bom_item>-ojtxp.
          bom_record-materialtype      = <bom_item>-mtart.
          bom_record-valuationclass    = VALUE #( material_valuation[ material = <bom_item>-idnrk ]-valuation_class OPTIONAL ).
          bom_record-componentquantity = <bom_item>-menge.
          CALL FUNCTION 'CONVERSION_EXIT_CUNIT_OUTPUT'
            EXPORTING
              input    = <bom_item>-meins
              language = sy-langu
            IMPORTING
              output   = bom_record-uom.
*          bom_record-uom               = <bom_item>-meins.
          bom_record-plant             = input_plant.
          bom_record-inputdate = input_date.
          bom_record-fgmaterialheader = header_bom_record-fgmaterialheader.
          bom_record-headerdescription = header_bom_record-headerdescription.
          bom_record-one         = VALUE #( header_quantity[ date = '01' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-two         = VALUE #( header_quantity[ date = '02' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-three       = VALUE #( header_quantity[ date = '03' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-four        = VALUE #( header_quantity[ date = '04' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-five        = VALUE #( header_quantity[ date = '05' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-six         = VALUE #( header_quantity[ date = '06' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-seven       = VALUE #( header_quantity[ date = '07' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-eight       = VALUE #( header_quantity[ date = '08' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-nine        = VALUE #( header_quantity[ date = '09' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-ten         = VALUE #( header_quantity[ date = '10' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-eleven      = VALUE #( header_quantity[ date = '11' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-twelve      = VALUE #( header_quantity[ date = '12' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-thirteen    = VALUE #( header_quantity[ date = '13' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-fourteen    = VALUE #( header_quantity[ date = '14' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-fifteen     = VALUE #( header_quantity[ date = '15' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-sixteen     = VALUE #( header_quantity[ date = '16' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-seventeen   = VALUE #( header_quantity[ date = '17' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-eighteen    = VALUE #( header_quantity[ date = '18' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-nineteen    = VALUE #( header_quantity[ date = '19' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-twenty      = VALUE #( header_quantity[ date = '20' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-twentyone   = VALUE #( header_quantity[ date = '21' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-twentytwo   = VALUE #( header_quantity[ date = '22' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-twentythree = VALUE #( header_quantity[ date = '23' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-twentyfour  = VALUE #( header_quantity[ date = '24' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-twentyfive  = VALUE #( header_quantity[ date = '25' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-twentysix   = VALUE #( header_quantity[ date = '26' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-twentyseven = VALUE #( header_quantity[ date = '27' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-twentyeight = VALUE #( header_quantity[ date = '28' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-twentynine  = VALUE #( header_quantity[ date = '29' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-thirty      = VALUE #( header_quantity[ date = '30' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.
          bom_record-thirtyone   = VALUE #( header_quantity[ date = '31' ]-totalqty OPTIONAL ) * <bom_detail>-basequantity * <bom_item>-menge.

          APPEND bom_record TO bom_records.
          CLEAR : bom_record,
                  <bom_item>.
        ENDLOOP.

        CLEAR  : <bom_detail>,
                 header_quantity,
                 header_bom_record,
*               bom_items,
*               bom_materials.
                 lt_stpox,
                 lt_cscmat.


      ENDLOOP.




      DATA : lv_schdulelast_day TYPE datum.

      CALL FUNCTION 'RP_LAST_DAY_OF_MONTHS'
        EXPORTING
          day_in            = sy-datum
        IMPORTING
          last_day_of_month = lv_schdulelast_day
        EXCEPTIONS
          day_in_no_date    = 1
          OTHERS            = 2.
      IF sy-subrc <> 0.
* Implement suitable error handling here
      ENDIF.

      IF lv_schdulelast_day = sy-datum.
        DATA(lv_dotimes) = 01.
      ELSE.
        lv_dotimes = lv_schdulelast_day+6(2) - sy-datum+6(2).
        lv_dotimes += 01.
      ENDIF.

      DATA(scduling_date) = sy-datum.


*    SELECT FROM @lt_stpox1   AS _stpox
      SELECT FROM @bom_records   AS _stpox
       INNER JOIN i_productplant   AS _marc
        ON _marc~product   = _stpox~childmaterial "idnrk
        AND _marc~plant    = _stpox~plant "werks
        LEFT OUTER JOIN i_materialdescription  AS matdesc
        ON matdesc~material   =  _marc~product
        LEFT OUTER JOIN i_purchasingdocumentitem  AS purchaseitem
        ON purchaseitem~material  =  _marc~product
         AND purchaseitem~plant   =    _marc~plant
        LEFT OUTER JOIN i_purchasingdocument  AS purchaseheader
        ON purchaseheader~purchasingdocument   = purchaseitem~purchasingdocument
        LEFT OUTER JOIN i_supplier  AS supplier
        ON supplier~supplier   =   purchaseheader~supplier
        LEFT OUTER JOIN mard       AS _mard
        ON _mard~matnr   = _marc~product
        AND _mard~werks   =  _marc~plant
        LEFT OUTER JOIN i_purgdocschedulelinebasic WITH PRIVILEGED ACCESS AS _eket
        ON _eket~purchasingdocument    =  purchaseitem~purchasingdocument
        AND _eket~purchasingdocumentitem   = purchaseitem~purchasingdocumentitem
        AND _eket~schedulelinedeliverydate BETWEEN @sy-datum AND @lv_schdulelast_day

        FIELDS

           _marc~plant                                AS  plant,
           _marc~product                              AS childmaterial,
           matdesc~materialdescription                AS childmatdesc,
           supplier~supplier                          AS vendorno,
           supplier~suppliername                      AS vendorname,
           _stpox~uom                                 AS uom, "mmein
           _marc~safetystockquantity                  AS safetystock,
           _mard~labst                                AS unrestrictedstock,
           _mard~insme                                AS qualitystock,
           _mard~labst + _mard~insme                  AS availablestock,
           _mard~lgort                                AS storageloc,
           _eket~purchasingdocument                   AS pono,
           _eket~purchasingdocumentitem               AS poitem,
           _eket~scheduleline                         AS scheduleline,
           _eket~schedulelinedeliverydate             AS deliverydate,
           _eket~schedulelineorderquantity            AS schedulequantity

        WHERE _marc~procurementtype  = 'F'
              INTO TABLE @DATA(stocks).


      DATA(lt_stock_unique) = stocks[].
      SORT lt_stock_unique BY  plant childmaterial. "deliverydate. "headermaterial
      DELETE ADJACENT DUPLICATES FROM lt_stock_unique COMPARING  plant childmaterial. "deliverydate. "ALL FIELDS ."

      " Getting unique materials
      DATA(stk_mat_temp) = stocks[].
      SORT stk_mat_temp BY  plant childmaterial storageloc. "headermaterial
      DELETE ADJACENT DUPLICATES FROM stk_mat_temp COMPARING  plant childmaterial storageloc. "headermaterial

      " Getting unique purchaseschedule quantity
      DATA(stk_schdulequan_temp) = stocks[].
      SORT stk_schdulequan_temp BY  plant childmaterial pono poitem scheduleline. "headermaterial
      DELETE ADJACENT DUPLICATES FROM stk_schdulequan_temp COMPARING pono poitem scheduleline.

      "Getting Unique vendors
      DATA(vendors)  = stocks[].
      SORT vendors BY   plant childmaterial vendorno vendorname. "headermaterial "deliverydate. "headermaterial
      DELETE ADJACENT DUPLICATES FROM vendors  COMPARING   plant childmaterial vendorno vendorname. "headermaterial


      DATA(lv_day) = sy-datum+6(2). " Extract DD from YYYYMMDD



      LOOP AT lt_stock_unique ASSIGNING FIELD-SYMBOL(<fs_stock>).

        stock_detail-plant               =   <fs_stock>-plant.
        stock_detail-childmaterial       =  |{ <fs_stock>-childmaterial ALPHA = OUT }|.
        stock_detail-childdescription    =   <fs_stock>-childmatdesc.
        stock_detail-uom                 =   <fs_stock>-uom.
        stock_detail-vendornovendername  =
                                             REDUCE string(
                                               INIT lv_string TYPE string
                                               FOR ls_vendor IN vendors
                                               WHERE ( childmaterial = <fs_stock>-childmaterial
                                                       AND plant       = <fs_stock>-plant )
                                               NEXT lv_string = COND string(
                                                                  WHEN lv_string CS |{ ls_vendor-vendorno ALPHA = OUT } - { ls_vendor-vendorname }|
                                                                  THEN lv_string
                                                                  ELSE COND string(
                                                                         WHEN lv_string IS INITIAL
                                                                         THEN |{ ls_vendor-vendorno  ALPHA = OUT } - { ls_vendor-vendorname }|
                   ELSE lv_string && '; ' && |{ ls_vendor-vendorno ALPHA = OUT } - { ls_vendor-vendorname }| ) )
                                  ).

        stock_detail-required =
                                      REDUCE bstmg(
                                        INIT lv_req TYPE bstmg
                                        FOR ls_bom IN bom_records
                                        WHERE ( childmaterial = <fs_stock>-childmaterial
                                                AND plant = <fs_stock>-plant )
                                        NEXT lv_req = lv_req +
                                          SWITCH #( lv_day
                                            WHEN '01' THEN ls_bom-one
                                            WHEN '02' THEN ls_bom-two
                                            WHEN '03' THEN ls_bom-three
                                            WHEN '04' THEN ls_bom-four
                                            WHEN '05' THEN ls_bom-five
                                            WHEN '06' THEN ls_bom-six
                                            WHEN '07' THEN ls_bom-seven
                                            WHEN '08' THEN ls_bom-eight
                                            WHEN '09' THEN ls_bom-nine
                                            WHEN '10' THEN ls_bom-ten
                                            WHEN '11' THEN ls_bom-eleven
                                            WHEN '12' THEN ls_bom-twelve
                                            WHEN '13' THEN ls_bom-thirteen
                                            WHEN '14' THEN ls_bom-fourteen
                                            WHEN '15' THEN ls_bom-fifteen
                                            WHEN '16' THEN ls_bom-sixteen
                                            WHEN '17' THEN ls_bom-seventeen
                                            WHEN '18' THEN ls_bom-eighteen
                                            WHEN '19' THEN ls_bom-nineteen
                                            WHEN '20' THEN ls_bom-twenty
                                            WHEN '21' THEN ls_bom-twentyone
                                            WHEN '22' THEN ls_bom-twentytwo
                                            WHEN '23' THEN ls_bom-twentythree
                                            WHEN '24' THEN ls_bom-twentyfour
                                            WHEN '25' THEN ls_bom-twentyfive
                                            WHEN '26' THEN ls_bom-twentysix
                                            WHEN '27' THEN ls_bom-twentyseven
                                            WHEN '28' THEN ls_bom-twentyeight
                                            WHEN '29' THEN ls_bom-twentynine
                                            WHEN '30' THEN ls_bom-thirty
                                            WHEN '31' THEN ls_bom-thirtyone
                                            ELSE 0 ) ).


        ls_stock-safety_stock              = ( REDUCE bstmg( INIT lv_safetystck TYPE bstmg
                                                         FOR ls_stck IN stk_mat_temp "stock_temp
                                                         WHERE ( childmaterial = <fs_stock>-childmaterial "#EC CI_STDSEQ
                                                         AND plant    = <fs_stock>-plant

                                                                )
                                                  NEXT lv_safetystck = lv_safetystck + ls_stck-safetystock ) ) .

        stock_detail-unrestrictedstock     = ( REDUCE bstmg( INIT lv_unrestck TYPE bstmg
                                                        FOR ls_unrestck IN stk_mat_temp "stock_temp
                                                        WHERE ( childmaterial = <fs_stock>-childmaterial "#EC CI_STDSEQ
                                                        AND plant    = <fs_stock>-plant

                                                               )
                                                 NEXT lv_unrestck = lv_unrestck + ls_unrestck-unrestrictedstock ) ) .

        stock_detail-qualitystock           = ( REDUCE bstmg( INIT lv_qtystck TYPE bstmg
                                                        FOR ls_qtystck IN stk_mat_temp "stock_temp
                                                        WHERE ( childmaterial = <fs_stock>-childmaterial "#EC CI_STDSEQ
                                                        AND plant    = <fs_stock>-plant

                                                               )
                                                 NEXT lv_qtystck = lv_qtystck + ls_qtystck-qualitystock ) ) .


        stock_detail-availablestock         = ( REDUCE bstmg( INIT lv_avblestk TYPE bstmg
                                                        FOR ls_avlstck IN stk_mat_temp "stock_temp
                                                        WHERE ( childmaterial = <fs_stock>-childmaterial "#EC CI_STDSEQ
                                                        AND plant    = <fs_stock>-plant

                                                               )
                                                 NEXT lv_avblestk = lv_avblestk + ls_avlstck-availablestock ) ) .


        DATA(lv_start_day)      = sy-datum+6(2).   " today's day (e.g., 14)

        DATA : lv_last_day TYPE sy-datum.

        CALL FUNCTION 'RP_LAST_DAY_OF_MONTHS'
          EXPORTING
            day_in            = sy-datum
          IMPORTING
            last_day_of_month = lv_last_day
          EXCEPTIONS
            day_in_no_date    = 1
            OTHERS            = 2.
        IF sy-subrc <> 0.
* Implement suitable error handling here
        ENDIF.

        DATA(lv_endday)   =  lv_last_day+6(2).


        " First OP.Stock = Available stock
        DATA(lv_opstock) = stock_detail-availablestock . "requiredqty.


        DO 31 TIMES.
          DATA(lv_index) = sy-index.  " 1 → 31

          IF lv_index < lv_start_day OR lv_index > lv_endday.
            " Before today = blank, after last day of month = blank
            CONTINUE.
          ENDIF.


          " current date (YYYYMMDD)
          DATA :lv_day2 TYPE n LENGTH 2.
          lv_day2 = lv_index.

          DATA(lv_date) = |{ sy-datum(6) }{ lv_day2 }|.

          DATA(lv_schedule)          =   REDUCE bstmg( INIT lv_schedulqty TYPE bstmg
                                                 FOR ls_schedulqty IN stk_schdulequan_temp "stock_temp
                                                 WHERE ( childmaterial = <fs_stock>-childmaterial "#EC CI_STDSEQ
                                                 AND plant    = <fs_stock>-plant
                                                 AND deliverydate   = lv_date              "<fs_stock>-deliverydate "#EC CI_STDSEQ

                                                        )
                                          NEXT lv_schedulqty = lv_schedulqty + ls_schedulqty-schedulequantity )  .



          DATA(lv_consumption)       =
                                           REDUCE bstmg(
                                             INIT lv_req TYPE bstmg
                                             FOR ls_bom IN bom_records
                                             WHERE ( childmaterial = <fs_stock>-childmaterial
                                                     AND plant         = <fs_stock>-plant )
                                             NEXT lv_req = lv_req +
                                               SWITCH #( lv_date+6(2)
                                                 WHEN '01' THEN ls_bom-one
                                                 WHEN '02' THEN ls_bom-two
                                                 WHEN '03' THEN ls_bom-three
                                                 WHEN '04' THEN ls_bom-four
                                                 WHEN '05' THEN ls_bom-five
                                                 WHEN '06' THEN ls_bom-six
                                                 WHEN '07' THEN ls_bom-seven
                                                 WHEN '08' THEN ls_bom-eight
                                                 WHEN '09' THEN ls_bom-nine
                                                 WHEN '10' THEN ls_bom-ten
                                                 WHEN '11' THEN ls_bom-eleven
                                                 WHEN '12' THEN ls_bom-twelve
                                                 WHEN '13' THEN ls_bom-thirteen
                                                 WHEN '14' THEN ls_bom-fourteen
                                                 WHEN '15' THEN ls_bom-fifteen
                                                 WHEN '16' THEN ls_bom-sixteen
                                                 WHEN '17' THEN ls_bom-seventeen
                                                 WHEN '18' THEN ls_bom-eighteen
                                                 WHEN '19' THEN ls_bom-nineteen
                                                 WHEN '20' THEN ls_bom-twenty
                                                 WHEN '21' THEN ls_bom-twentyone
                                                 WHEN '22' THEN ls_bom-twentytwo
                                                 WHEN '23' THEN ls_bom-twentythree
                                                 WHEN '24' THEN ls_bom-twentyfour
                                                 WHEN '25' THEN ls_bom-twentyfive
                                                 WHEN '26' THEN ls_bom-twentysix
                                                 WHEN '27' THEN ls_bom-twentyseven
                                                 WHEN '28' THEN ls_bom-twentyeight
                                                 WHEN '29' THEN ls_bom-twentynine
                                                 WHEN '30' THEN ls_bom-thirty
                                                 WHEN '31' THEN ls_bom-thirtyone
                                                 ELSE 0 ) ).

          DATA: lv_clstock TYPE bstmg.

          " Closing stock
          lv_clstock = ( lv_opstock + lv_schedule ) - lv_consumption.

          " Text with newline
          DATA(lv_value) =
            |Op.Stock: { lv_opstock }{ cl_abap_char_utilities=>newline }| &&
            |Schedule: { lv_schedule }{ cl_abap_char_utilities=>newline }| &&
            |Consumption: { lv_consumption }{ cl_abap_char_utilities=>newline }| &&
            |Cl.Stock: { lv_clstock }|.




          DATA(lv_crit) = 0.
          DATA(lv_ratio) = 0.

          IF lv_consumption > lv_opstock.
            lv_crit = 1. " Red
          ELSEIF lv_opstock > lv_consumption.
            IF lv_consumption IS INITIAL.
              " avoid division by zero → treat as shortage
              lv_crit = 1. " Red (or handle as you prefer)
            ELSE.
*              lv_ratio = ( lv_opstock * 100 ) / lv_consumption.
              lv_ratio = ( lv_opstock / lv_consumption ) * 100.
              IF lv_ratio <= 110.
                lv_crit = 2. " Yellow
              ELSE.
                lv_crit = 3. " Green
              ENDIF.
            ENDIF.
          ENDIF.

          DATA(lv_icon) = SWITCH string( lv_crit
                    WHEN 1 THEN '🔴'
                    WHEN 2 THEN '🟡'
                    WHEN 3 THEN '🟢'
                    ELSE '⚪' ).
          " -------------------------------

**          CASE lv_index.
**            WHEN 1.
**              stock_detail-one          = lv_value.
**              stock_detail-one_crit     = lv_crit.
**            WHEN 2.   stock_detail-two          = lv_value.
**            WHEN 3.   stock_detail-three        = lv_value.
**            WHEN 4.   stock_detail-four         = lv_value.
**            WHEN 5.   stock_detail-five         = lv_value.
**            WHEN 6.   stock_detail-six          = lv_value.
**            WHEN 7.   stock_detail-seven        = lv_value.
**            WHEN 8.   stock_detail-eight        = lv_value.
**            WHEN 9.   stock_detail-nine         = lv_value.
**            WHEN 10.  stock_detail-ten          = lv_value.
**            WHEN 11.  stock_detail-eleven       = lv_value.
**            WHEN 12.  stock_detail-twelve       = lv_value.
**            WHEN 13.  stock_detail-thirteen     = lv_value.
**            WHEN 14.  stock_detail-fourteen     = lv_value.
**            WHEN 15.  stock_detail-fifteen      = lv_value.
**            WHEN 16.  stock_detail-sixteen      = lv_value.
**            WHEN 17.  stock_detail-seventeen    = lv_value.
**            WHEN 18.  stock_detail-eighteen     = lv_value.
**            WHEN 19.  stock_detail-nineteen     = lv_value.
**            WHEN 20.  stock_detail-twenty       = lv_value.
**            WHEN 21.
**              stock_detail-twentyone    = lv_value.
**
**            WHEN 22.  stock_detail-twentytwo    = lv_value.
**            WHEN 23.  stock_detail-twentythree  = lv_value.
**            WHEN 24.  stock_detail-twentyfour   = lv_value.
**            WHEN 25.  stock_detail-twentyfive   = lv_value.
**            WHEN 26.  stock_detail-twentysix    = lv_value.
**            WHEN 27.  stock_detail-twentyseven  = lv_value.
**            WHEN 28.  stock_detail-twentyeight  = lv_value.
**            WHEN 29.  stock_detail-twentynine  = lv_value.
**            WHEN 30.  stock_detail-thirty      = lv_value.
**            WHEN 31.  stock_detail-thirtyone   = lv_value.
**          ENDCASE.

          CASE lv_index.
            WHEN 1.
              stock_detail-one        = |{ lv_icon }  { lv_value }|.
*              stock_detail-one_crit   = lv_crit.
            WHEN 2.
              stock_detail-two        = |{ lv_icon }  { lv_value }|.
*              stock_detail-two_crit   = lv_crit.
            WHEN 3.
              stock_detail-three      = |{ lv_icon }  { lv_value }|.
*              stock_detail-three_crit = lv_crit.
            WHEN 4.
              stock_detail-four       = |{ lv_icon }  { lv_value }|.
*              stock_detail-four_crit  = lv_crit.
            WHEN 5.
              stock_detail-five       = |{ lv_icon }  { lv_value }|.
*              stock_detail-five_crit  = lv_crit.
            WHEN 6.
              stock_detail-six        = |{ lv_icon }  { lv_value }|.
*              stock_detail-six_crit   = lv_crit.
            WHEN 7.
              stock_detail-seven      = |{ lv_icon }  { lv_value }|.
*              stock_detail-seven_crit = lv_crit.
            WHEN 8.
              stock_detail-eight      = |{ lv_icon }  { lv_value }|.
*              stock_detail-eight_crit = lv_crit.
            WHEN 9.
              stock_detail-nine       = |{ lv_icon }  { lv_value }|.
*              stock_detail-nine_crit  = lv_crit.
            WHEN 10.
              stock_detail-ten        = |{ lv_icon }  { lv_value }|.
*              stock_detail-ten_crit   = lv_crit.
            WHEN 11.
              stock_detail-eleven     = |{ lv_icon }  { lv_value }|.
*              stock_detail-eleven_crit = lv_crit.
            WHEN 12.
              stock_detail-twelve     = |{ lv_icon }  { lv_value }|.
*              stock_detail-twelve_crit = lv_crit.
            WHEN 13.
              stock_detail-thirteen   = |{ lv_icon }  { lv_value }|.
*              stock_detail-thirteen_crit = lv_crit.
            WHEN 14.
              stock_detail-fourteen   = |{ lv_icon }  { lv_value }|.
*              stock_detail-fourteen_crit = lv_crit.
            WHEN 15.
              stock_detail-fifteen    = |{ lv_icon }  { lv_value }|.
*              stock_detail-fifteen_crit = lv_crit.
            WHEN 16.
              stock_detail-sixteen    = |{ lv_icon }  { lv_value }|.
*              stock_detail-sixteen_crit = lv_crit.
            WHEN 17.
              stock_detail-seventeen  = |{ lv_icon }  { lv_value }|.
*              stock_detail-seventeen_crit = lv_crit.
            WHEN 18.
              stock_detail-eighteen   = |{ lv_icon }  { lv_value }|.
*              stock_detail-eighteen_crit = lv_crit.
            WHEN 19.
              stock_detail-nineteen   = |{ lv_icon }  { lv_value }|.
*              stock_detail-nineteen_crit = lv_crit.
            WHEN 20.
              stock_detail-twenty     = |{ lv_icon }  { lv_value }|.
*              stock_detail-twenty_crit = lv_crit.
            WHEN 21.
              stock_detail-twentyone  = |{ lv_icon }  { lv_value }|.
*              stock_detail-twentyone_crit = lv_crit.
            WHEN 22.
              stock_detail-twentytwo  = |{ lv_icon }  { lv_value }|.
*              stock_detail-twentytwo_crit = lv_crit.
            WHEN 23.
              stock_detail-twentythree = |{ lv_icon }  { lv_value }|.
*              stock_detail-twentythree_crit = lv_crit.
            WHEN 24.
*              stock_detail-twentyfour = lv_value.
              stock_detail-twentyfour = |{ lv_icon } Op.Stock: { lv_opstock }{ cl_abap_char_utilities=>newline }Schedule: { lv_schedule }{ cl_abap_char_utilities=>newline }  Consumption: { lv_consumption }{ cl_abap_char_utilities=>newline }Cl.Stock: {
lv_clstock } |.
*              stock_detail-twentyfour_crit = lv_crit.
            WHEN 25.
*              stock_detail-twentyfive = lv_value.
              stock_detail-twentyfive = |{ lv_icon } Op.Stock: { lv_opstock }{ cl_abap_char_utilities=>newline }Schedule: { lv_schedule }{ cl_abap_char_utilities=>newline }  Consumption: { lv_consumption }{ cl_abap_char_utilities=>newline }Cl.Stock: {
lv_clstock } |.
*              stock_detail-twentyfive_crit = lv_crit.
            WHEN 26.
*              stock_detail-twentysix  = lv_value.
              stock_detail-twentysix  =  |{ lv_icon }  { lv_value }|.
            WHEN 27.
              stock_detail-twentyseven = |{ lv_icon }  { lv_value }|.
*              stock_detail-twentyseven_crit = lv_crit.
            WHEN 28.
              stock_detail-twentyeight = |{ lv_icon }  { lv_value }|.
*              stock_detail-twentyeight_crit = lv_crit.
            WHEN 29.
              stock_detail-twentynine = |{ lv_icon }  { lv_value }|.
*              stock_detail-twentynine_crit = lv_crit.
            WHEN 30.
              stock_detail-thirty    = |{ lv_icon }  { lv_value }|.
*              stock_detail-thirty_crit = lv_crit.
            WHEN 31.
              stock_detail-thirtyone = |{ lv_icon }  { lv_value }|.
*              stock_detail-thirtyone_crit = lv_crit.
          ENDCASE.


          " Tomorrow opening = today's closing
          lv_opstock = lv_clstock.



        ENDDO.

        APPEND stock_detail TO stock_details.
        CLEAR stock_detail.

      ENDLOOP.




      DATA(max_rows) = lines( stock_details ).
      DATA(max_index) = COND int8( WHEN top IS NOT INITIAL AND top > 0
                                   THEN top + skip
                                   ELSE 0 ).



      IF top = 1.
        max_rows = 1.


        SELECT  FROM @stock_details AS _stock_details
             FIELDS *
             WHERE plant = @input_plant  "@facet_serial_no
               AND childmaterial = @facet_childmaterial
             INTO TABLE @records.

        IF sy-subrc = 0.
        ELSE.
        ENDIF.

      ELSE.
        SELECT  FROM @stock_details AS _stock_details
        FIELDS *
     ORDER BY @sort_string
        INTO TABLE @records
        UP TO @max_index ROWS.

        IF sy-subrc = 0 AND skip IS NOT INITIAL.
          DELETE records TO skip.
        ENDIF.
      ENDIF.

      IF io_request->is_total_numb_of_rec_requested(  ).
        io_response->set_total_number_of_records( CONV #( max_rows ) )."lines( stock_details ) ).
        io_response->set_data( records ).
      ENDIF.
    ENDIF.

  ENDMETHOD.


  METHOD read_filters.
    result-material_filter = VALUE #( filters_pair[ name = zstockadequacyreport_c=>material ]-range OPTIONAL ).
    result-plant_filter    = VALUE #( filters_pair[ name = zstockadequacyreport_c=>plant ]-range OPTIONAL ).
    result-month_filter    = VALUE #( filters_pair[ name = zstockadequacyreport_c=>month ]-range OPTIONAL ).
    result-childmaterial_filter  =  VALUE #( filters_pair[ name = zstockadequacyreport_c=>CHILD_MATERIAL ]-range OPTIONAL ).
  ENDMETHOD.

ENDCLASS.
***************************************************************************************************************************

class ZSTOCKADEQUACYREPORT_C definition
  public
  abstract
  final
  create public .

public section.

  constants MATERIAL type ABP_FIELD_NAME value 'FGMATERIALHEADER' ##NO_TEXT.
  constants MONTH type ABP_FIELD_NAME value 'INPUTDATE' ##NO_TEXT.
  constants PLANT type ABP_FIELD_NAME value 'PLANT' ##NO_TEXT.
  constants CHILD_MATERIAL type ABP_FIELD_NAME value 'CHILDMATERIAL' ##NO_TEXT.
  constants DEFAULT_ORDER type CHAR256 value 'PLANT ASCENDING' ##NO_TEXT.
  constants:
    BEGIN OF sort_order,
                 ascending  TYPE string VALUE ' ascending',
                 descending TYPE string VALUE ' descending',
               END OF sort_order .
  constants:
    BEGIN OF special_character,
                 comma_with_space TYPE string VALUE `, `,
                 hyphen           TYPE string VALUE `-`,
               END OF special_character .
protected section.
private section.
ENDCLASS.



CLASS ZSTOCKADEQUACYREPORT_C IMPLEMENTATION.
ENDCLASS.

**********************************************************************************************************
