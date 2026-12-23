# EC2-Automation-Using-Lambda
AWS EC2 Auto Scheduler Using AWS Lambda
Automatically start and stop Amazon EC2 instances according to employee
working hours. The project uses instance tags and an AWS Lambda function
to help reduce unnecessary EC2 running time while keeping instances
available during scheduled shifts.
Project objective
A company may have employees working in different shifts, time zones,
and locations. Instead of leaving every EC2 instance running all day,
this project checks each tagged instance's employee schedule and starts
or stops the instance accordingly.

Working days: Monday to Friday
Weekly holidays: Saturday and Sunday
Automation: AWS Lambda with Python and Boto3
Scheduling approach: Run the Lambda function periodically using a
trigger configured in AWS.
AWS services used
- Amazon EC2 --- virtual machines that are started and stopped.
- AWS Lambda --- runs the scheduling logic.
- AWS IAM --- grants Lambda permission to describe, start, and
  stop EC2 instances.
- Amazon CloudWatch Logs --- stores Lambda execution logs and
  helps with troubleshooting.
Architecture / workflow
1. Create the EC2 instances.
2. Add schedule-related tags to each instance.
3. Create an IAM execution role for Lambda with the required EC2
   permissions and CloudWatch logging permissions.
4. Create a Python Lambda function and add the scheduling code.
5. Configure a recurring trigger to invoke the Lambda function at a
   suitable interval.
6. Lambda finds instances tagged AutoSchedule=Enabled.
7. For each matching instance, Lambda reads the employee's time zone,
   workdays, and shift tags.
8. Lambda starts an instance during its employee's working hours and
   stops it outside those hours.
9. Review CloudWatch Logs and verify the EC2 instance states.
Example employee schedule
  Employee   Shift       Working hours
  Sandeep    Morning     04:00--06:00
Sandeep    Evening     19:00--21:00
Snehal     Night       21:00--02:00
Paras      Morning     11:00--16:00
Om         Afternoon   14:00--16:00
Om         Night       01:00--03:00

The example schedule above is illustrative. Set the tags on each EC2
instance to match the employee and schedule assigned to that instance.
EC2 instance tags
Add the following tags to each instance that should be managed:
  Tag key                 Example value           Purpose
  Employee              Snehal                Employee assigned to
the instance

  AutoSchedule          Enabled               Opts the instance into
automation

  TimeZone              Asia/Kolkata          Time zone used to
evaluate the shift

  WorkDays              MON,TUE,WED,THU,FRI   Days on which the
schedule applies

  Shift1                21:00-02:00           First working interval
Shift2                ...                   Optional additional
interval
Use Shift1, Shift2, and further Shift-prefixed tags for employees
with multiple shifts. Use 24-hour time in HH:MM-HH:MM format. For
example, 19:00-21:00.

Instances without AutoSchedule=Enabled are not managed by this
function.
IAM permissions
Create an IAM role for the Lambda function and attach:
- AWSLambdaBasicExecutionRole for CloudWatch Logs.
- A least-privilege EC2 policy allowing the function to:
  - ec2:DescribeInstances
  - ec2:StartInstances
  - ec2:StopInstances
For a production environment, restrict start/stop permissions to the
intended resources where supported, and review the policy before
deployment. Do not store AWS access keys in the source code.
Lambda function code
Create a Lambda function using a supported Python runtime. The code uses
the Lambda execution role's credentials automatically.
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

        # Normal shift, for example 09:00-17:00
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
Deployment steps
1. Create EC2 instances: Launch the instances you want to manage.
2. Add tags: Add AutoSchedule=Enabled, the employee name, time
   zone, workdays, and one or more shift tags.
3. Create the IAM role: Choose Lambda as the trusted service and
   attach the logging and EC2 permissions described above.
4. Create the Lambda function: Choose Python, select the IAM role,
   and paste the code.
5. Deploy the code: Save and deploy the Lambda function.
6. Configure a recurring trigger: Set the trigger to invoke the
   function regularly (for example, every 5 minutes). The trigger is
   required for automatic operation; a manual test invocation alone
   does not create a recurring schedule.
7. Test: Run a test invocation and inspect the returned started,
   stopped, and unchanged instance ID lists.
8. Verify: Check the EC2 console to confirm that instance states
   change as expected.
9. Review logs: Open CloudWatch → Logs → Log groups and select the
   Lambda function's log group.
Testing and verification
- Confirm that only instances tagged AutoSchedule=Enabled are
  evaluated.
- Test an instance with a current working interval and confirm it is
  started.
- Test an instance outside its working interval and confirm it is
  stopped.
- Confirm Saturday and Sunday are treated as non-working days.
- Check the Lambda response and CloudWatch logs for errors.
- Verify the final state in the EC2 Instances page.
Important notes and limitations
- Overnight shifts: The supplied time-window logic treats the
  period after midnight as part of the overnight interval when the
  current day is a configured workday. If a shift begins on Friday
  night and continues into Saturday, this simple implementation may
  stop the instance after midnight because Saturday is not a
  configured workday. A production implementation should explicitly
  account for the previous day's overnight shift.
- Time zones: Use valid IANA time-zone names, such as
  Asia/Kolkata.
- Trigger frequency: A recurring trigger is needed. The actual
  start/stop time can be delayed by up to the trigger interval.
- Instance states: The function only requests a start when an
  instance is stopped and a stop when it is running. Other states
  are left unchanged.
- Cost and safety: Check the current AWS pricing and Free Tier
  terms for your account and region. EC2 usage, storage, logging, and
  other resources may incur charges. Test with a non-critical instance
  before applying the automation to important workloads.
- Production readiness: Add structured logging, error handling,
  validation for tag values, and safeguards for instances that must
  never be stopped.

Skills demonstrated
- AWS EC2 instance management
- AWS Lambda and Python automation
- IAM roles and permissions
- EC2 resource tagging
- Time-zone-aware scheduling
- CloudWatch logging and troubleshooting
