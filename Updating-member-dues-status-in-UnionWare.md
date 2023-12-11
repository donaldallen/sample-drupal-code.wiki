When working on anything relating to Grey Cards, you will likely need to set a user's `DuesStatus` to `Unsigned Dues`.

To do so, make sure you are only referencing [Third Party Database's test database](https://github.com/donaldallen/sample-drupal-code/wiki/Third Party Database).

1. First figure out a `MemberID` you want to test with. We typically use `409945`.
2. In Postman, go to the **`GET` Member** request, and update the URL so the `MemberID` is `409945`. So `http://blackboard_test.abcclient.org/api/uwapi/member/409945`. We do this because all of Third Party Database's other endpoints expect the `PersonID`, not the `MemberID`, so you are making this request to get the `PersonID`. Sometimes they are the same, and in this case it is.
3. Next, use the **Update Member Dues Status** `POST` request in Postman. The body of the request should already be setup to change the DuesStatus to `Unsigned Dues`. So you will need to update the URL and the `PersonID` in the body to use the `PersonID` you got from the previous step.
4. Send.

Now, when you login to your local ABC CLIENT instance (or ABC CLIENT UAT) with `409945` (you can update the password any way you like, or you can masquerade):

![bdfb05a6-fb25-4699-9031-d1b898885582](https://github.com/donaldallen/sample-drupal-code/assets/453784/b6d186e2-2b0f-4bce-8ec8-7f425ff008e1)

you should be brought to the Grey Card signing page here at `/grey-card`.

![bcfed7c6-fe19-4e19-9e19-537218b89997](https://github.com/donaldallen/sample-drupal-code/assets/453784/6fc42661-28b8-4891-aa58-0a1362146dfa)

## Troubleshooting
If for whatever reason you signed in and didn't get the Grey Card screen, double check that you did the above steps correctly. It's also possible that Pegasus didn't get the updated user information from Third Party Database for whatever reason. You can force a user sync by going to:

```https://abcclient-middleware-uat.hidden.net/api/members/409945/update```