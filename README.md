# Universal 360 Component

A flexible, configurable 360-degree customer profile component for Salesforce Lightning Experience.

![Universal 360 Component](https://img.shields.io/badge/Salesforce-Lightning-00A1E0?logo=salesforce)
![API Version](https://img.shields.io/badge/API%20Version-56.0-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## Overview

The Universal 360 Component is a powerful Aura component that provides a dynamic, visually appealing customer profile view with:

- **19 Configurable Fields** across 4 customizable sections
- **Progress Bars** with dynamic color coding for KPIs
- **Product Integration Badges** (Analytics, Commerce, Marketing, Service, etc.)
- **Inline Flow-Based Configuration** for easy setup
- **Light/Dark Mode Support** with customizable themes
- **Responsive Design** that works on desktop and mobile

## Features

### ✨ Key Capabilities

- **Header Section**: Profile image, name, and subtitle
- **Section 1-3**: Configurable field groups with icons and labels
- **KPI Section**: Up to 4 metrics with optional progress bars
- **Visual Customization**: Background colors, images, and icon themes
- **Flow Integration**: Built-in configuration flow for easy setup
- **Junction Object**: Link Universal 360 records to any Salesforce object

### 🎨 Customization Options

- Custom background colors or images
- Light/dark icon themes
- Single or two-column layouts
- Dynamic progress bar colors with configurable thresholds
- Product/service badges

## Installation

### Prerequisites

- Salesforce org (Developer, Enterprise, or Unlimited Edition)
- Salesforce CLI or SFDX installed
- API version 56.0 or higher

### Option 1: Using Salesforce CLI

```bash
# Clone the repository
git clone https://github.com/[your-org]/Universal-360-Component.git
cd Universal-360-Component

# Authenticate to your org
sf org login web --alias myorg

# Deploy to your org
sf project deploy start --target-org myorg

# Assign permission set
sf org assign permset --name Universal_360_Access --target-org myorg
```

### Option 2: Using Unlocked Package

```bash
# Install the package (Package ID will be provided after packaging)
sf package install --package 04t... --target-org myorg --wait 10

# Assign permission set
sf org assign permset --name Universal_360_Access --target-org myorg
```

## Quick Start

### 1. Create a Universal 360 Record

Navigate to the **Universal 360** tab and create a new record:

1. Set the **Name** (e.g., "Customer Profile")
2. Configure fields 1-19 with your data
3. Set labels and icons for each field
4. Enable/disable sections as needed
5. Save the record

### 2. Link to Other Records

Create a **Universal 360 Child** record to link your configuration to any Salesforce record:

1. Set **Universal 360 Id** to your configuration record
2. Set **Universal Record Id** to the target record ID (e.g., Contact, Account)
3. Save

### 3. Add to Lightning Page

1. Edit a Lightning Record Page in Lightning App Builder
2. Drag the **xdo_dc_universal360** component onto the page
3. Configure component properties:
   - Background color or image
   - Icon theme (light/dark)
   - Layout options (single/two-column)
   - Progress bar settings
4. Save and activate the page

## Configuration

### Component Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `backgroundColor` | String | - | Hex color code for background |
| `overrideBackground` | String | - | URL to background image |
| `inverseIconColors` | Boolean | false | Use light icons on dark background |
| `twoColumn` | Boolean | false | Display sections in two columns |
| `dynamicProgressBar` | Boolean | true | Enable color-coded progress bars |
| `threshold1` | Integer | 20 | Lower threshold for progress (%) |
| `threshold2` | Integer | 80 | Upper threshold for progress (%) |
| `displayPencil` | Boolean | false | Show edit button |

### Field Mapping

The component supports 19 fields organized into 4 sections:

- **Section 1** (Contact Info): Fields 1-4
- **Section 2** (Additional Info): Fields 5-9
- **Section 3** (Extended Info): Fields 10-15 (includes image field)
- **Section 4** (KPIs): Fields 16-19 (with progress bars)

Each field has:
- Value field
- Label field
- Icon field

## Examples

### Contact 360 View

```javascript
// Example field configuration
Field 1: Full Name
Field 2: Email Address
Field 3: Phone Number
Field 4: Mailing Address
Field 16: Engagement Score (with progress bar)
Field 17: Purchase Propensity (with progress bar)
```

### Account 360 View

```javascript
// Example field configuration
Field 1: Account Name
Field 2: Industry
Field 3: Annual Revenue
Field 4: Headquarters Location
Field 16: Health Score (with progress bar)
Field 17: Renewal Probability (with progress bar)
```

## Documentation

- [Installation Guide](docs/INSTALLATION.md)
- [Configuration Guide](docs/CONFIGURATION.md)
- [API Reference](docs/API_REFERENCE.md)
- [Examples](docs/EXAMPLES.md)

## Architecture

### Components

- **Aura Component**: `xdo_dc_universal360`
- **Apex Controller**: `DataCloud_Universal360Controller`
- **Custom Objects**: 
  - `xdo_dc_universal_360__c` (Configuration)
  - `xdo_dc_Universal_360_Child__c` (Junction)
- **Flow**: `xdo_dc_Universal_360_Add_Modify_Flow`

### Data Model

```
xdo_dc_universal_360__c (Configuration Record)
    ├── 19 Field Values
    ├── 19 Field Labels
    ├── 19 Field Icons
    ├── 4 Section Toggles
    └── 3 Progress Bar Toggles

xdo_dc_Universal_360_Child__c (Junction)
    ├── Universal_360_Id__c → xdo_dc_universal_360__c
    └── Universal_Record_Id__c → Any Salesforce Record
```

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## Support

- **Issues**: [GitHub Issues](https://github.com/[your-org]/Universal-360-Component/issues)
- **Discussions**: [GitHub Discussions](https://github.com/[your-org]/Universal-360-Component/discussions)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Built for the Salesforce community
- Inspired by Data Cloud 360-degree customer views
- Uses Salesforce Lightning Design System (SLDS)

## Changelog

### Version 1.0.0 (Initial Release)
- Core Universal 360 component
- 19 configurable fields across 4 sections
- Progress bar support with dynamic colors
- Flow-based configuration
- Light/dark mode support
- Responsive design

---

**Made with ❤️ for the Salesforce Community**

