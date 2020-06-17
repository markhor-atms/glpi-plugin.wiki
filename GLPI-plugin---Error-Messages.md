All itemtypes may produce the error messages from GLPI, depending on
their HTTP verb. Additional errors messages are below.

### PluginFlyvemdmAgent

-   addItem

  HTTP Status   Error Symbol       Error Message
  ------------- ------------------ -------------------------------------
  400           ERROR\_GLPI\_ADD   Unable to find an enrollment method

-   updateItem

  HTTP Status   Error Symbol          Error Message
  ------------- --------------------- -----------------------------------------------
  400           ERROR\_GLPI\_UPDATE   The fleet of the device does not longer exist
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_UPDATE   The target fleet does not exist
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_UPDATE   The device is not enrolled yet
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_UPDATE   Timeout querying the device
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_UPDATE   Timeout querying the device inventory

-   deleteItem

  HTTP Status   Error Symbol          Error Message
  ------------- --------------------- ----------------------------------------------------------------
  400           ERROR\_GLPI\_DELETE   Failed to find the guest user profile
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_DELETE   Failed to remove guest habilitation for the user of the device
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_DELETE   Failed to delete the device
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_DELETE   Failed to delete documents attached to the device
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_DELETE   Timeout querying the device inventory

### PluginFlyvemdmFile

-   addItem

  HTTP Status   Error Symbol       Error Message
  ------------- ------------------ -----------------------
  400           ERROR\_GLPI\_ADD   Could not upload file

-   updateItem

  HTTP Status   Error Symbol           Error Message
  ------------- ---------------------- -----------------------
  200 ERRO      R\_GLPI\_UPDATE File   successfully uploaded
  -----------   -----------------      -------------
  207           ERROR\_GLPI\_UPDATE    Could not upload file
  -----------   -----------------      -------------
  400           ERROR\_GLPI\_UPDATE    Could not save file

### PluginFlyvemdmFleet\_Policy

-   addItem

  HTTP Status   Error Symbol       Error Message
  ------------- ------------------ ----------------------------------------------
  400           ERROR\_GLPI\_ADD   Fleet and policy must be specified
  -----------   --------------     -------------
  400           ERROR\_GLPI\_ADD   Policy not found
  -----------   --------------     -------------
  400           ERROR\_GLPI\_ADD   Incorrect value for this policy
  -----------   --------------     -------------
  400           ERROR\_GLPI\_ADD   Cannot find the target fleet
  -----------   --------------     -------------
  400           ERROR\_GLPI\_ADD   Cannot apply a policy on a not managed fleet
  -----------   --------------     -------------
  400           ERROR\_GLPI\_ADD   The requirements for this policy are not met
  -----------   --------------     -------------
  400           ERROR\_GLPI\_ADD   Failed to apply the policy

-   updateItem

  HTTP Status   Error Symbol          Error Message
  ------------- --------------------- ----------------------------------------------
  400           ERROR\_GLPI\_UPDATE   Policy not found
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_UPDATE   Incorrect value for this policy
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_UPDATE   Cannot find the target fleet
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_UPDATE   Cannot apply a policy on a not managed fleet
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_UPDATE   The requirements for this policy are not met
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_UPDATE   Failed to apply the policy

-   deleteItem

  HTTP Status   Error Symbol          Error Message
  ------------- --------------------- ----------------------------------------------
  400           ERROR\_GLPI\_DELETE   Policy not found
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_DELETE   Fleet not found
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_DELETE   Incorrect value for this policy
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_DELETE   Cannot find the target fleet
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_DELETE   Cannot apply a policy on a not managed fleet
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_DELETE   The requirements for this policy are not met
  -----------   -----------------     -------------
  400           ERROR\_GLPI\_DELETE   Failed to apply the policy


