Welcome to the test wiki!
public with sharing class lwcCSVUploaderController {

    @AuraEnabled
    public static Error_Handling_Message__mdt geterrorhandlingmessages(){
        Error_Handling_Message__mdt ehm=[SELECT CSV_format_error__c,Multiple_parent_error__c,No_file_error__c,One_parent_error__c FROM Error_Handling_Message__mdt WHERE DeveloperName='Error_Handling_Messages' LIMIT 1];

        return ehm;
    }
    

      @AuraEnabled
    public static List<PPP_CRLI__c> saveCRLIFile(String base64Data) {

        system.debug('base64Data'+base64Data);

        try{

        Boolean bypassSecurity = PPP_Util.getSecurityCheck('lwcCSVUploaderController');

                String adt=JSON.deserializeUntyped(base64Data).toString();
                system.debug('adt'+adt);

list<PPP_Change_Request__c> crToInsert = new list<PPP_Change_Request__c>();

list<PPP_CRLI__c> lstCCToInsert = new list<PPP_CRLI__c>();


        list<String> lstCSVLines = adt.split('\n');

decimal numoflines=lstCSVLines.size();
decimal maxlmtoflines=20;

decimal calccrlist=lstCSVLines.size()/maxlmtoflines;
Long numberofcrrequired=calccrlist.round(system.roundingmode.up);

for(Integer j=0;j<numberofcrrequired;j++){
    PPP_Change_Request__c chngrqst = new PPP_Change_Request__c();
chngrqst.CR_Status__c='Draft';
crToInsert.add(chngrqst);
}
if(Schema.sObjectType.PPP_Change_Request__c.isCreateable()  || bypassSecurity){
insert crToInsert;
}


        for(Integer i = 1; i < lstCSVLines.size(); i++){


            PPP_CRLI__c chngrqstlnitms = new PPP_CRLI__c();


            String csvLine = lstCSVLines[i];


            String prevLine = csvLine;
            Integer startIndex;
            Integer endIndex;
            
            while(csvLine.indexOf('"') > -1){
            
                if(startIndex == null){
                    startIndex = csvLine.indexOf('"');
                    csvLine = csvLine.substring(0, startIndex) + ':quotes:' + csvLine.substring(startIndex+1, csvLine.length());
                }else{
                    if(endIndex == null){
                        endIndex = csvLine.indexOf('"');
                        csvLine = csvLine.substring(0, endIndex) + ':quotes:' + csvLine.substring(endIndex+1, csvLine.length());
                    }
                }
                
                if(startIndex != null && endIndex != null){
                    String sub = csvLine.substring(startIndex, endIndex);
                    sub = sub.replaceAll(',', ':comma:');
                    csvLine = csvLine.substring(0, startIndex) + sub + csvLine.substring(endIndex, csvLine.length());
                    startIndex = null;
                    endIndex = null;
                }
            }
            
            List<String> csvRowData = new List<String>();


            for(String column : csvLine.split(',')){


                column = column.replaceAll(':quotes:', '').replaceAll(':comma:', ',');


                csvRowData.add(column);


            }

            //chngrqstlnitms.PPP_CRLI_Change_Request__c	= csvRowData[0];
            if(csvRowData[0]!=NULL && csvRowData[0]!=''){
             chngrqstlnitms.CRLI_Target_Program__c	= csvRowData[0];
            }
            if(csvRowData[1]!=NULL && csvRowData[1]!=''){
            chngrqstlnitms.CRLI_Target_Project__c	= csvRowData[1];
            }
            if(csvRowData[2]!=NULL  && csvRowData[2]!=''){
            chngrqstlnitms.CRLI_Target_Milestone__c	= csvRowData[2];
            }
            if(csvRowData[3]!=NULL && csvRowData[3]!=''){
            chngrqstlnitms.CRLI_Target_Task__c	= csvRowData[3];
            }
            chngrqstlnitms.CRLI_Target_Field_API_Name__c	= csvRowData[4];
            chngrqstlnitms.CRLI_Target_Change_Field__c	= csvRowData[5];
            chngrqstlnitms.CRLI_Submitter_Notes__c	= csvRowData[6];
            chngrqstlnitms.CRLI_Old_Value__c	= csvRowData[7];
            chngrqstlnitms.New_Value__c	= csvRowData[8];
            chngrqstlnitms.CRLI_Target_Record_API_Name__c	= csvRowData[9];
            chngrqstlnitms.CRLI_Target_Record_Object_Type__c	= csvRowData[10];
            chngrqstlnitms.CRLI_Change_Type__c	= csvRowData[11];
            chngrqstlnitms.CRLI_Target_Field_Type__c	= csvRowData[12];
            chngrqstlnitms.Scope_Change__c	= Boolean.valueOf(csvRowData[13]);
            chngrqstlnitms.Dependency_Impacted__c	= Boolean.valueOf(csvRowData[14]);
            chngrqstlnitms.Subtask__c	= Boolean.valueOf(csvRowData[15]);
            chngrqstlnitms.Party_Action__c	= csvRowData[16];
            chngrqstlnitms.Party_Name__c= csvRowData[17];
decimal currntrcord=i;

decimal getcrnum=currntrcord/maxlmtoflines;
Long upperroundcr=getcrnum.round(system.roundingmode.up);  
Long lowerroundcr=getcrnum.round(system.roundingmode.down);  
Integer lstindexnum=integer.valueOf(lowerroundcr);
if(upperroundcr==lowerroundcr) {      
 chngrqstlnitms.PPP_CRLI_Change_Request__c=crToInsert[lstindexnum-1].Id;
}
else{
  chngrqstlnitms.PPP_CRLI_Change_Request__c=crToInsert[lstindexnum].Id;  
}

            
system.debug('chngrqstlnitms'+chngrqstlnitms);

            lstCCToInsert.add(chngrqstlnitms);
        }

        

if(Schema.sObjectType.PPP_CRLI__c.isCreateable() || bypassSecurity){
        
        insert lstCCToInsert;
}
        }catch(Exception e){
            throw new AuraHandledException('An erro has occured during the DML operation'+e.getMessage());
        }



        return [Select Id,Name, PPP_CRLI_Change_Request__c,PPP_CRLI_Change_Request__r.Name,
        CRLI_Target_Program__c,CRLI_Target_Program__r.Name,CRLI_Target_Project__c,CRLI_Target_Project__r.Name,
        CRLI_Target_Milestone__c,CRLI_Target_Milestone__r.Name,
        CRLI_Target_Task__c,CRLI_Target_Task__r.Name,CRLI_Target_Field_API_Name__c,
        CRLI_Target_Change_Field__c,CRLI_Submitter_Notes__c,CRLI_Old_Value__c,New_Value__c,
        CRLI_Target_Record_API_Name__c,CRLI_Target_Record_Object_Type__c,CRLI_Change_Type__c,
        CRLI_Target_Field_Type__c,Scope_Change__c,Dependency_Impacted__c,Subtask__c,Party_Action__c,
        Party_Name__c From PPP_CRLI__c Where CreatedDate>=:Date.TODAY() and createdbyId=:userInfo.getUserId()];
    }



}