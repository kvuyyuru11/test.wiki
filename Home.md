Welcome to the test wiki!
 @isTest
public with sharing class LwCCSVUploaderControllerTest {
   @TestSetup
    public static void setupData()
    {
        PPP_TaskTriggerHandler.bypassValidation = true;
        PPP_MilestoneTriggerHandler.bypassValidation = true;
        PPP_CRLI_TestDataSetup.BasicSetUp();
        
    }
    @IsTest
    public static void validateFileUploadTest()
    {
        Test.startTest();
String milestoneId = [SELECT Id from PPP_Milestone__c LIMIT 1].get(0).Id;

 String filestring='CRLI_Target_Program__c,CRLI_Target_Project__c,CRLI_Target_Milestone__c,CRLI_Target_Task__c,CRLI_Target_Field_API_Name__c,CRLI_Target_Change_Field__c,CRLI_Submitter_Notes__c,CRLI_Old_Value__c,New_Value__c,CRLI_Target_Record_API_Name__c,CRLI_Target_Record_Object_Type__c,CRLI_Change_Type__c,CRLI_Target_Field_Type__c,Scope_Change__c,Dependency_Impacted__c,Subtask__c,Party_Action__c,Party_Name__c\n NULL,NULL,'+milestoneId+',NULL,BCC_Status__c,Status,Statustest,,Audit Validation,PPP_Milestone__c,Milestone,Other,Text,FALSE,TRUE,FALSE,NULL,NULL';
lwcCSVUploaderController.saveCRLIFile(filestring);
Test.stopTest();
    }
}