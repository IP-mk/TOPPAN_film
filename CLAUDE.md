# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static web-based network visualization application that displays TOPPAN film patent keyword relationships using Sigma.js. The application visualizes connections between patent keywords in an interactive graph, with support for search, filtering, and detailed node information display.

**Technology Stack:**
- Sigma.js (graph visualization library)
- jQuery (DOM manipulation and utilities)
- Fancybox (modal dialogs)
- Pure HTML/CSS/JavaScript (no build process required)

## Project Structure

```
/
├── index.html          # Main HTML page
├── config.json         # Visualization configuration (titles, legend, features, sigma settings)
├── data.json           # Network graph data (nodes and edges in JSON format)
├── js/
│   ├── main.js         # Core application logic
│   ├── sigma/          # Sigma.js library and plugins (parseJson, parseGexf)
│   ├── jquery/         # jQuery library
│   └── fancybox/       # Fancybox library for modals
├── css/                # Stylesheets (style.css, tablet.css)
└── images/             # Image assets
```

## Running the Application

### Local Development

The application must be served through a web server (not file://) because it loads JSON data via AJAX requests.

**Using Python:**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

**Using Node.js (http-server):**
```bash
npx http-server -p 8000
```

**Using PHP:**
```bash
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

### Web Server Configuration

For production deployment, ensure proper MIME types are configured:

- **IIS**: Use `web.config` (already included)
- **Apache**: Rename `htaccess_example` to `.htaccess`

Both configure MIME types for `.json` (application/json) and `.gexf` (text/xml) files.

## Architecture

### Main Application Flow

1. **Initialization** (`main.js:22-33`):
   - Loads `config.json` (or custom config via `?config=file.json` query parameter)
   - Validates configuration type is "network"
   - Calls `setupGUI()` when DOM is ready

2. **GUI Setup** (`setupGUI()` function):
   - Populates page elements (title, logo, legend, intro text)
   - Initializes search and cluster selector components
   - Calls `initSigma()` to initialize visualization

3. **Sigma Initialization** (`initSigma()` function):
   - Configures Sigma.js with drawing, graph, and mouse properties from config
   - Loads graph data from `data.json` (supports both JSON and GEXF formats)
   - Binds node click events and configures hover behavior
   - Calls `configSigmaElements()` after data loads

4. **Event Binding** (`configSigmaElements()` function):
   - Configures hover behavior ("dim" or "hide" based on config)
   - Sets up zoom controls, search functionality, and cluster selection
   - Handles URL hash routing for direct node access

### Key Components

**Search Component** (`Search` constructor):
- Real-time keyword search through graph nodes
- Regex-based matching with minimum 3 characters
- Activates matching nodes and displays results

**Cluster Component** (`Cluster` constructor):
- Groups nodes by color attribute
- Provides dropdown selector for filtering by group
- Shows member count for each cluster

**Node Interaction:**
- `nodeActive(id)`: Displays detailed information for a node and its connections
- `nodeNormal()`: Resets view to show all nodes
- `showCluster(color)`: Filters graph to show only nodes in a specific color group

### Data Format

**config.json Structure:**
```json
{
  "type": "network",
  "version": "1.0",
  "data": "data.json",  // Path to graph data
  "logo": { "file": "", "link": "", "text": "" },
  "text": { "title": "", "intro": "", "more": "" },
  "legend": { "nodeLabel": "", "edgeLabel": "", "colorLabel": "" },
  "features": {
    "search": true,
    "groupSelectorAttribute": false,
    "hoverBehavior": "dim"  // or "hide"
  },
  "informationPanel": {
    "groupByEdgeDirection": false,
    "imageAttribute": false  // or attribute name for node images
  },
  "sigma": {
    "drawingProperties": { /* label, edge, hover styles */ },
    "graphProperties": { /* node/edge size ranges */ },
    "mouseProperties": { /* zoom ratios */ }
  }
}
```

**data.json Structure:**
```json
{
  "nodes": [
    {
      "id": "uniqueId",
      "label": "Display Name",
      "x": 0, "y": 0,  // Position coordinates
      "size": 10.0,
      "color": "rgb(255,0,0)",
      "attributes": {
        "type": "Category",  // or "Keyword"
        /* additional custom attributes */
      }
    }
  ],
  "edges": [
    {
      "id": "edgeId",
      "source": "nodeId1",
      "target": "nodeId2",
      "label": "Connection Type",
      "color": "rgb(0,0,0)"
    }
  ]
}
```

## Making Changes

### Modifying Visualization Appearance

**Change colors, sizes, or styles:**
- Edit `config.json` → `sigma.drawingProperties` and `sigma.graphProperties`

**Change text labels:**
- Edit `config.json` → `text` and `legend` sections

**Enable/disable features:**
- Edit `config.json` → `features` section

### Updating Graph Data

**To update the network:**
1. Edit `data.json` with new nodes and edges
2. Ensure all edge `source` and `target` IDs match existing node IDs
3. Reload the page

**Data can be generated from:**
- Gephi (export as JSON or GEXF)
- Custom scripts that generate the required JSON structure
- Other network analysis tools

### Customizing Behavior

**Hover behavior options** (`config.json` → `features.hoverBehavior`):
- `"dim"`: Grays out unconnected nodes (implemented at `main.js:208-248`)
- `"hide"`: Hides unconnected nodes (implemented at `main.js:250-274`)

**Connection grouping** (`config.json` → `informationPanel.groupByEdgeDirection`):
- `true`: Separates connections into "Incoming", "Outgoing", and "Mutual"
- `false`: Shows all connections in a single list

## Common Issues

**JSON files not loading:**
- Ensure you're using a web server, not opening `index.html` directly
- Check browser console for CORS errors
- Verify JSON file syntax is valid

**Graph not displaying:**
- Check browser console for JavaScript errors
- Verify `data.json` format matches expected structure
- Ensure node IDs in edges exist in nodes array

**Search not working:**
- Search requires minimum 3 characters
- Search is case-insensitive and uses regex matching
- Check that node labels are properly set in `data.json`

## Browser Compatibility

The application supports:
- Modern browsers (Chrome, Firefox, Safari, Edge)
- IE9+ (with excanvas.js for canvas support)

For IE compatibility, `excanvas.js` is conditionally loaded in the HTML.
