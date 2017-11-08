# to see the rules that are created
aws events list-rules

$ aws events list-targets-by-rule --rule "quiz-dev-HelloEventsRuleSchedule2-1GDZ8MG4XIKYI"
{
    "Targets": [
        {
            "Id": "helloSchedule",
            "Arn": "arn:aws:lambda:us-east-1:160619113767:function:quiz-dev-hello"
        }
    ]
}
