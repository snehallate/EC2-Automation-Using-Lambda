# EC2-Automation-Using-Lambda
🌟 Project at a glance
Imagine a team of developers working in different shifts. Their EC2
instances do not need to run all day when nobody is using them.

AWS EC2 Auto Scheduler checks each opted-in EC2 instance's employee
schedule and automatically requests a start or stop action based on the
employee's local time.

  Project detail   Description
  Goal             Reduce unnecessary EC2 running time
Automation       AWS Lambda
Language         Python
AWS compute      Amazon EC2
Permissions      AWS IAM
Monitoring       Amazon CloudWatch Logs
Working days     Monday--Friday
Weekly off       Saturday--Sunday
Core idea: Tag an EC2 instance with an employee schedule, and let
Lambda evaluate whether it should be running.

🧭 How it works
```mermaid
flowchart TD
    A[Recurring trigger] --> B[AWS Lambda function]
    B --> C[Find EC2 instances tagged AutoSchedule=Enabled]
    C --> D[Read employee and schedule tags]
    D --> E[Check local time, shift and workday]
    E --> F{Inside working hours?}
    F -->|Yes| G[Start stopped instance]
    F -->|No| H[Stop running instance]
    G --> I[CloudWatch Logs]
    H --> I
```
☁️ AWS services
  Service                             Role in this project
  Amazon EC2                      Hosts the instances being scheduled

  AWS Lambda                      Executes the Python scheduling
logic

  AWS IAM                         Gives Lambda permission to manage
selected EC2 instances
Amazon CloudWatch Logs          Helps review executions and
troubleshoot errors
👥 Sample employee shift plan
The project document uses the following sample schedule:

  Employee   Shift       Local working hours
  Sandeep    Morning     04:00--06:00
Sandeep    Evening     19:00--21:00
Snehal     Night       21:00--02:00
Paras      Morning     11:00--16:00
Om         Afternoon   14:00--16:00
Om         Night       01:00--03:00

Weekly schedule: Monday to Friday. Saturday and Sunday are treated
as weekly holidays.
🏷️ Configure EC2 tags
Add schedule tags to every EC2 instance that should be managed by the
function.

  Key              Example value           Why it is used
  Employee       Snehal                Identifies the assigned employee
AutoSchedule   Enabled               Opts the instance into automation
TimeZone       Asia/Kolkata          Defines the employee's local time zone
WorkDays       MON,TUE,WED,THU,FRI   Defines working days
Shift1         21:00-02:00           Defines a working interval
Shift2         ...                   Optional additional interval

Use 24-hour time in HH:MM-HH:MM format. Add more tags such as Shift2
when an employee has multiple shifts.

Only instances with AutoSchedule=Enabled are selected by the
function.
🔐 IAM setup
Create an IAM execution role for Lambda.

Attach: - AWSLambdaBasicExecutionRole for CloudWatch logging. - An EC2
permissions policy that allows: - ec2:DescribeInstances -
ec2:StartInstances - ec2:StopInstances

For real workloads, follow least-privilege access and restrict the role
to the intended resources wherever supported. Do not put AWS access keys
in the code.
🧑‍💻 Lambda implementation
Create a Lambda function with a supported Python runtime and use the
following code.
import boto3
from datetime import datetime
from zoneinfo import ZoneInfo

ec2 = boto3.client("ec2")


def is_working_now(tags):
    timezone = tags.get("TimeZone", "Asia/Kolkata")

    work_days = tags.get(
        "WorkDays",
        "MON,TUE,WED,THU,FRI"
    ).split(",")

    now = datetime.now(ZoneInfo(timezone))

    days = ["MON", "TUE", "WED", "THU", "FRI", "SAT", "SUN"]
    today = days[now.weekday()]

    if today not in work_days:
        return False

    current_minutes = now.hour * 60 + now.minute

    shifts = [
        value for key, value in tags.items()
        if key.startswith("Shift")
    ]

    for shift in shifts:
        start, end = shift.split("-")

        sh, sm = map(int, start.split(":"))
        eh, em = map(int, end.split(":"))

        start_minutes = sh * 60 + sm
        end_minutes = eh * 60 + em

        # Same-day shift, for example 09:00-17:00
        if start_minutes < end_minutes:
            if start_minutes <= current_minutes < end_minutes:
                return True

        # Overnight shift, for example 21:00-02:00
        else:
            if current_minutes >= start_minutes or current_minutes < end_minutes:
                return True

    return False


def lambda_handler(event, context):
    paginator = ec2.get_paginator("describe_instances")

    started = []
    stopped = []
    unchanged = []

    for page in paginator.paginate(
        Filters=[
            {
                "Name": "tag:AutoSchedule",
                "Values": ["Enabled"]
            }
        ]
    ):
        for reservation in page["Reservations"]:
            for instance in reservation["Instances"]:
                instance_id = instance["InstanceId"]
                state = instance["State"]["Name"]

                tags = {
                    tag["Key"]: tag["Value"]
                    for tag in instance.get("Tags", [])
                }

                should_run = is_working_now(tags)

                if should_run and state == "stopped":
                    ec2.start_instances(InstanceIds=[instance_id])
                    started.append(instance_id)

                elif not should_run and state == "running":
                    ec2.stop_instances(InstanceIds=[instance_id])
                    stopped.append(instance_id)

                else:
                    unchanged.append(instance_id)

    return {
        "statusCode": 200,
        "body": {
            "started": started,
            "stopped": stopped,
            "unchanged": unchanged
        }
    }
🚀 Implementation steps
1. Launch EC2 instances --- create the instances you want to
   manage.
2. Add tags --- configure the employee, time zone, workdays and
   shift tags.
3. Create the IAM role --- allow Lambda to describe, start and stop
   the intended instances and write logs.
4. Create the Lambda function --- choose Python and attach the IAM
   execution role.
5. Add the code --- paste the Python implementation and deploy it.
6. Configure a recurring trigger --- invoke the function
   periodically, for example every five minutes. A manual test does not
   create automatic recurring execution.
7. Test the function --- inspect the returned lists of started,
   stopped and unchanged instance IDs.
8. Check CloudWatch Logs --- review the latest execution and any
   errors.
9. Verify EC2 states --- confirm the expected instances are running
   or stopped.
🧪 Testing checklist
- [ ] An instance with AutoSchedule=Enabled is evaluated.
- [ ] An instance without the tag is not managed.
- [ ] A stopped instance is started during a configured shift.
- [ ] A running instance is stopped outside configured working hours.
- [ ] Saturday and Sunday are treated as non-working days.
- [ ] CloudWatch Logs show the function execution.
- [ ] EC2 instance states match the expected result.
⚠️ Important limitations
- Overnight shifts: This sample checks the current day's
  WorkDays before evaluating shifts. A shift that begins on Friday
  and continues into Saturday may therefore be handled incorrectly
  after midnight. A production version should account for the previous
  day's overnight shift.
- Trigger timing: Actions happen when the recurring trigger
  invokes Lambda, so they may occur up to one trigger interval after a
  shift boundary.
- Tag validation: Invalid time-zone names or incorrectly formatted
  shift values can cause errors. Validate tag values before using this
  in production.
- Instance safety: Test on non-critical instances first. Add
  exclusions for instances that must never be stopped.
- AWS charges: Check current AWS pricing and Free Tier terms. EC2
  storage, runtime, logs and related resources may incur charges.
📁 Repository structure
aws-ec2-auto-scheduler/
│
├── README.md
└── lambda_function.py
🎯 Skills demonstrated
AWS EC2 · AWS Lambda · Python · Boto3 · IAM · CloudWatch ·
Resource Tagging · Time-Zone Scheduling · Cloud Cost Optimization
