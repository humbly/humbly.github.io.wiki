**If someone is inquiring about a domain, this is the format of the contact form URLs:**

http://park.io/domains/contact/[domain_name]

***

**Park.io push process:**

1) Sender initiates a push [should send the receiver an email with a push URL]
2) Receiver accepts a push by following the URL [https://park.io/orders/push/<push code>]

***

**Manually add credit to an account:**

`SELECT * FROM metadata WHERE model = 'User' and foreign_id IN (SELECT id FROM users where [something to uniquely identify the user]);`

If the user already has an account_credit:

`UPDATE metadata SET value = '[existing account credit amount + new account credit amount]' WHERE id = [take it from the previous SELECT];`

If the user doesn't have an account_credit:

`INSERT INTO metadata (model, foreign_id, name, value, created, modified) VALUES ('User', [take it from the previous SELECT], 'account_credit', [account credit amount], NOW(), NOW());`