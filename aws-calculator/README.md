# AWS Pricing Calculator Guide

A practical guide for DevOps engineers on using the AWS Pricing Calculator to estimate cloud infrastructure costs.

## What is AWS Pricing Calculator?

The AWS Pricing Calculator is a tool that helps estimate monthly and annual costs for AWS services. It allows you to configure services, set usage parameters, and get detailed cost breakdowns before deploying infrastructure.

## Two Versions Available

AWS provides two versions of the calculator:

1. **Guest Version** - Accessible without AWS account
2. **AWS Console Version** - Available to registered AWS users

![Guest Calculator Main Screen](images/AwsCalculatorGuestMainScreen.png)

## Guest Version

**Access the calculator**: [AWS Pricing Calculator (Guest)](https://calculator.aws/)

### Key Features

**Share Button**
- Saves calculator state and generates a shareable link
- **Critical**: Click Share after each important change to prevent data loss
- The link allows access from any browser or device with saved progress

![Share Link](images/AwsCalculatorGuestShareLink.png)

**Export Button**
- Generates PDF reports for clients or documentation
- Useful for sharing cost estimates with stakeholders

![Export Options](images/AwsCalculatorGuestExport.png)

**Add Service Button**
- Opens the AWS service selection page
- Search and add services to your estimate

![Service Selection](images/AwsCalculatorGuestChooseService.png)

**Create Group Button**
- Organizes related services into groups
- Useful for grouping services by microservice or project component

![Create Group](images/AwsCalculatorGuestCreateGroup.png)

## AWS Console Version

### Access

1. Go to [aws.amazon.com/console](https://aws.amazon.com/console)
2. Sign in to your AWS account
3. Search for "billing"
4. Select "Billing and Cost Management"
5. Choose "Pricing Calculator" from the left menu

![Console Sign In](images/AwsCalculatorConsoleSignIn.png)
![Billing Menu](images/AwsCalculatorConsoleBillingAndCostManagement.png)
![Pricing Calculator](images/AwsCalculatorConsoleBillingAndCostManagementPricingCalculator.png)

### Features

**Create Workload Estimate**
- Click "Create Workload Estimate" to start a new calculation
- Name your estimate and select rates (before discounts recommended)

![Create Estimate](images/AwsCalculatorConsoleCreatenewEstimate.png)

**Add Service Options**
- **Historical Usage from My Accounts**: Import data from existing AWS infrastructure
- **New Services**: Manually add services (same as Guest version)
- **Previously Saved Estimate URL**: Import Guest version calculator via share link

![Add Service Options](images/AwsCalculatorConsoleAddServiceOptions.png)

## Which Version to Use?

**Recommended: Guest Version**

**Advantages:**
- Better user interface
- Fewer bugs and issues
- Easy sharing via link
- No AWS account required

**Console Version Advantages:**
- Auto-saves (no need to regenerate links)
- Can import data from existing AWS architecture

**Console Version Disadvantages:**
- Less intuitive UI
- Contains functional bugs
- More complex workflow

## Common Mistakes and Tips

### 1. Forgetting to Share
**Mistake**: Not clicking Share button after changes  
**Impact**: Calculator state may be lost  
**Solution**: Click Share after each critical change and save the link

### 2. Input Values
- Use realistic, average values for your use case
- Consider peak vs. average usage
- Account for growth over time

### 3. Free Tier
- AWS Free Tier is not automatically applied in calculations
- First 12 months free tier benefits must be calculated separately
- Review Free Tier limits for each service

### 4. Region Selection
- Choose the region closest to your users
- Costs vary by region
- Ensure all services in a group use the same region

### 5. Export for Clients
- Use PDF export for professional reports
- Include service breakdowns and assumptions
- Document any manual adjustments

## Practical Example: S3 + Lambda Architecture

**Scenario**: Image compression service
- Image uploaded to S3 triggers Lambda function
- Lambda optimizes image and saves back to S3

**S3 Configuration:**
- Region: US East (Virginia)
- Storage: 10 GB/month (S3 Standard)
- Average object size: 4 MB
- PUT requests: 3,000/month
- GET requests: 30,000/month

**Lambda Configuration:**
- Architecture: ARM (cheaper and faster than x86)
- Requests: 3,000/month
- Duration: 1,000 ms (1 second)
- Memory: 512 MB
- Ephemeral storage: 512 MB (first 512 MB free)

**Result**: Total monthly cost calculated and displayed in summary view.

## Summary

1. Two versions exist: Guest (recommended) and AWS Console
2. Guest version offers better UI and fewer bugs
3. Always use Share button to save progress
4. Export PDF for client reports
5. Use groups to organize services by project or microservice
6. Select appropriate regions and realistic usage values
7. Remember Free Tier is not automatically included

## Additional Resources

- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS Free Tier](https://aws.amazon.com/free/)

---

## 👤 Author

<div align="left">

**Yahor Dubrouski**

[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@ProDevOpsTraining)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yahor-dubrouski/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YahorDubrouski)

</div>
