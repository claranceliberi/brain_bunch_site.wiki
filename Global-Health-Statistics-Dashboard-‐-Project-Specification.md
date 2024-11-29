# Global Health Statistics Dashboard - Project Specification

## Problem Statement
Healthcare professionals, researchers, and the general public need easy access to global health statistics to understand health trends and make informed decisions. While this data exists across various organizations, it's often difficult to visualize and compare health metrics across different countries and time periods in a user-friendly way.

## Solution Overview
A web-based dashboard that aggregates and visualizes global health data from the WHO API, allowing users to:
- Compare health metrics across countries
- Visualize trends over time
- Filter and sort data based on various health indicators
- Export or share insights easily

## Available Resources

### Primary API: WHO GHO (Global Health Observatory) API
Base URL: https://ghoapi.azureedge.net/api/

Key Endpoints:
1. `/WHOSIS_000001` - Life expectancy data
2. `/WHOSIS_000002` - Child mortality rate
3. `/DEVICES_01` - Healthcare facility availability
4. `/RSUD_02` - Healthcare spending per capita

Example API Call:
```javascript
// Get life expectancy data for all countries
https://ghoapi.azureedge.net/api/WHOSIS_000001?$filter=TimeDim ge 2015

// Get specific country data
https://ghoapi.azureedge.net/api/WHOSIS_000001?$filter=CountryCode eq 'USA'
```

Response Format:
```json
{
  "value": [
    {
      "Id": "string",
      "CountryCode": "string",
      "Country": "string",
      "TimeDim": 2022,
      "Value": 78.5,
      "Type": "string"
    }
  ]
}
```

## Core Features

### 1. Country Comparison
- Select up to 3 countries for comparison
- View side-by-side metrics
- Highlight differences and trends

### 2. Metric Visualization
- Line charts for temporal trends
- Bar charts for direct comparisons
- Clear indication of data gaps or uncertainties

### 3. Data Filtering
- By year range (2015-2023)
- By region/continent
- By development status

### 4. User Interactions
- Interactive charts (hover for details)
- Sort countries by any metric
- Filter out incomplete data sets

### 5. Error Handling
- Clear error messages for API failures
- Fallback UI for missing data
- Loading states for data fetching

## Technical Constraints
- Frontend-only implementation (React)
- No backend required (direct API calls)
- Must handle API rate limiting
- Mobile-responsive design

## Non-Functional Requirements
1. Performance
   - Load time < 3 seconds
   - Smooth chart interactions
   - Efficient API call bundling

2. Usability
   - Intuitive interface
   - Clear data presentation
   - Helpful tooltips for metrics

3. Reliability
   - Graceful error handling
   - Data validation
   - Offline error messages

## Out of Scope
- User authentication
- Data persistence
- Custom backend APIs
- Complex data analysis
- Historical data before 2015

## Implementation Guidelines
1. Use React with Vite for fast development
2. Implement Recharts for visualizations
3. Use Tailwind CSS for styling
4. Handle API calls with Axios or Fetch
5. Implement proper error boundaries
