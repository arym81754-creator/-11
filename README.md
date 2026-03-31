# -11{
  "name": "防抓拍提醒",
  "description": "到达指定路口自动弹窗提醒，包含锦龙花园及经开区所有点位",
  "icon": {
    "glyph": "🚨",
    "color": "#FF3B30"
  },
  "actions": [
    {
      "identifier": "is.workflow.actions.locationmonitor",
      "parameters": {
        "WFWorkflowLocationMonitorRegion": {
          "center": {
            "latitude": 34.7411,
            "longitude": 113.8284
          },
          "radius": 300,
          "trigger": "onArrival"
        }
      },
      "name": "到达位置"
    },
    {
      "identifier": "is.workflow.actions.alert",
      "parameters": {
        "WFAlertMessage": "⚠️凤栖路×锦瑞路：闯红灯、逆行、压线、不按导向车道",
        "WFAlertSound": true
      },
      "name": "显示提醒"
    },
    {
      "identifier": "is.workflow.actions.locationmonitor",
      "parameters": {
        "WFWorkflowLocationMonitorRegion": {
          "center": {
            "latitude": 34.7429,
            "longitude": 113.8291
          },
          "radius": 250,
          "trigger": "onArrival"
        }
      },
      "name": "到达位置"
    },
    {
      "identifier": "is.workflow.actions.alert",
      "parameters": {
        "WFAlertMessage": "⚠️凤栖路×四海路：违停、逆行、不礼让行人",
        "WFAlertSound": true
      },
      "name": "显示提醒"
    },
    {
      "identifier": "is.workflow.actions.locationmonitor",
      "parameters": {
        "WFWorkflowLocationMonitorRegion": {
          "center": {
            "latitude": 34.7448,
            "longitude": 113.8319
          },
          "radius": 350,
          "trigger": "onArrival"
        }
      },
      "name": "到达位置"
    },
    {
      "identifier": "is.workflow.actions.alert",
      "parameters": {
        "WFAlertMessage": "⚠️锦瑞路×前程大道：闯红灯、逆行、压线、不按导向",
        "WFAlertSound": true
      },
      "name": "显示提醒"
    },
    {
      "identifier": "is.workflow.actions.locationmonitor",
      "parameters": {
        "WFWorkflowLocationMonitorRegion": {
          "center": {
            "latitude": 34.7165,
            "longitude": 113.7882
          },
          "radius": 300,
          "trigger": "onArrival"
        }
      },
      "name": "到达位置"
    },
    {
      "identifier": "is.workflow.actions.alert",
      "parameters": {
        "WFAlertMessage": "⚠️经开13大街×经南三路：闯红灯、逆行、压线",
        "WFAlertSound": true
      },
      "name": "显示提醒"
    },
    {
      "identifier": "is.workflow.actions.locationmonitor",
      "parameters": {
        "WFWorkflowLocationMonitorRegion": {
          "center": {
            "latitude": 34.7045,
            "longitude": 113.8120
          },
          "radius": 300,
          "trigger": "onArrival"
        }
      },
      "name": "到达位置"
    },
    {
      "identifier": "is.workflow.actions.alert",
      "parameters": {
        "WFAlertMessage": "⚠️经开20大街×经南八路：闯红灯、逆行、压线",
        "WFAlertSound": true
      },
      "name": "显示提醒"
    }
  ],
  "workflow": {
    "WFWorkflowClientVersion": "1100",
    "WFWorkflowMinimumClientVersion": 411,
    "WFWorkflowIcon": {
      "WFWorkflowIconGlyphNumber": 59516,
      "WFWorkflowIconStartColor": 65557,
      "WFWorkflowIconHue": 0,
      "WFWorkflowIconStep": 0
    },
    "WFWorkflowImportQuestions": [],
    "WFWorkflowTypes": [
      "NCWorkflowInteractiveType"
    ]
  }
}
