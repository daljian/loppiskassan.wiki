# Loppiskassan (Ad-Hoc flee market)
Loppiskassan is a multi-tenant, ad-hoc flee market cashier service that supports following activities
* Open & close flee markets ad-hoc
* Assign salesmen to flee market
* Assign cashiers to flee market
* register purchases
* Create sales reports
* Push individual sales reports to salesmen

There are three types of human entities
* admin
* salesman
* cashier

## The typical workflow 
### Before the market open
1. A human creates a flee market ad-hoc, and become admin of that flee market. 
2. Admin configure properties of that flee market, such as commision percentage (eg split between flee market organiser and salesmen), number of salesmen for the market and information and rules to be acknowledged by salesmen.
3. Admin distribute personal self provisioning URLs to salesmen, or enter salesmen information manually.
4. Salesmen receiving self provisioning link will need to read and abide to the rules, including privacy statement of the flee market before accepting the role as salesman. Basic information such as email, or phone number needs to be entered so that admin can give the salesmen their sales report after flee market closes.
### When market is open
5. Admin generate one-time link and send to cashier.
   * Cashier receiving this link will be presented with a cashier UI (implicit logged in) for this flee market which allows purchase registrations to be made.
   * Cashier also has limited UI to edit recent purchases to correct any mistakes made.
   * Cashier can sign out at any time, and would need to get another one-time link to become cashier again. 
   * Likewise the admin can at any time revoke cashier privileges to any cashier at any time.
### After market closed
6. Admin closes the flee market and all cashier priviledges are revoked, ie no more purchases can be registered. 
   * Admin can re-open the flee market, or leave it closed.
7. Admin can push sales reports to all salesmen that have an email registered.
8. Admin can mark salesman as paid once salesman has collected the earnings.
9. Admin can download complete purchase records for any offline processing.

## Create flee market
![](https://github.com/daljian/loppiskassan/blob/master/Create%20flee%20market%20-%20step%201.png)

## Assign salesmen
![](https://github.com/daljian/loppiskassan/blob/master/Create%20flee%20market%20-%20step%201-Page-2.png)




