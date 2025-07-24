Welcome to the Apex-Scenarios wiki!
1. _**Write a Trigger to prevent users from deleting accounts. This is because system Administrator has all the permissions, we cannot change the permissions. **_

trigger AccountTrigger on Account (before delete)
{
   AccountTriggerHndler.run();
}

public class AccountTriggerHandler
{
public static void run()
{
switch on Trigger.OperationType
{
when BEFORE_DELETE
{
  List<Account> lstAccount = Trigger.Old;

          Profile currentUserProfile = [SELECT Name FROM Profile 
                                     		WHERE Id =: UserInfo.getProfileId()];
                
                if(currentUserProfile.Name != 'System Administrator')
                {        
                for(Account a:lstAccount)
                   {
                                       
                            a.addError('only System Administrators can delete the account');
                    }
                }   
}
}
}
}
