Using the [Splunk token system](http://docs.splunk.com/Documentation/Splunk/latest/Alert/EmailNotificationTokens) to send specific values to the Slack alert works exactly the same as for sending an email alert.

However, when you use the token system and there are multiple results for the alert, only one event is used to expand the $result.<fieldname>$ tokens.

To work around that the macro system has been incorporated in the slackalert script. To use a macro, simply put { and } around a fieldname like this: {fieldname}

Now, when there are multiple results returned by the search, the slackalert script will send out a single alert that contains all of the result values and expand the macro for each result.