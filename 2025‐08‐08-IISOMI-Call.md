# Participants
  * Bernd Zeuner
  * Jonathan Sadler
  * Scott Mansfield
  * Italo Busi

# Discussions
  * GitHub issues: 
     * [#315](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/315)
       * Discussed and identified YANG testing required to validate that logic can be added to existing leafs based on new identities added by other modules.  For example:  Base Identity has FOO-1 and FOO-2 and there is a leaf called baseint that has must statements to allow specific ranges depending on the identity used.  For example FOO-1 the range must be 1-100 and for FOO-2 the range must be 101-200.  This is possible using YANG like this...

```
      leaf fooint-with-identity {
        type int16 {
          range "0..2500";
        }
        must
          "(not(derived-from-or-self(../fooidentity, 'FOO-1-IDENTITY')) or (../fooint-with-identity >= 1 and ../fooint-with-identity <=100))" {
            error-message "FOO-1 range is 1-100";
          }
        must
          "(not(derived-from-or-self(../fooidentity, 'FOO-2-IDENTITY')) or (../fooint-with-identity >= 101 and ../fooint-with-identity <=200))" {
            error-message "FOO-2 range is 101-200";
          }
        description
          "testing identity extensions";
```

However, there is not a straightforward way to add a must statement to fooint-with-identity leaf for another identity defined in another module.  In order for the must to be considered, the base yang module would have to change.  The augmenting module would need to create a new leaf called extended-fooint-with-identity and copy over the must statements from the base and add the new must statements for the added identities.  Then the application would need to use that new leaf and not the leaf from the base.

My initial reaction is to simply document the range and must statements and point out it will be an implementation decision to enforce not something that is enforced by libyang.

The situation is even worse for enums because enums can not be extended at all outside of the module that defines the enum.

# Admin
  * [IISOMI Calendar](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-home/wiki/IISOMI-Meetings-Calendar)