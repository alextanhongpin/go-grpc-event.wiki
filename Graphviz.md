```dot
digraph G {
  compound = true;

  subgraph cluster_0 {
     label = "Backend"; 
     "gRPC Server Photo";

     subgraph cluster_0_1 {
       label = "gRPC Server Event";
       struct1 [shape=record, label="{Auth0| Slack Webhook API| OpenTracing Client|MongoDB Client}" ]
     }

    subgraph cluster_0_2 {
      label = "Storage"
      "MongoDB"
    }

    subgraph cluster_0_3 {
      label = "Telemetry"
      "Jaeger OpenTracing"
    }

    subgraph cluster_0_4 {
      label = "REST API"
      "Event Backup API"
    }

    "gRPC Server Photo" -> "Jaeger OpenTracing" [lhead=cluster_0_3]
    "gRPC Server Photo" -> "MongoDB" [lhead=cluster_0_2]
     struct1 -> "Jaeger OpenTracing" [ltail=cluster_0_1, lhead=cluster_0_3]
     struct1 -> "MongoDB" [ltail=cluster_0_1, lhead=cluster_0_2]
  }

  subgraph cluster_1 {
     label = "API Gateway"
     "gRPC Gateway";
  }

  subgraph cluster_2 {
    label = "Frontend"
     "Vue + Vuex";
  }

  subgraph cluster_3 {
    label = "Slack"
    struct1 -> "#engineersmy" [label = "Notifies when new events are created"]
  }

  subgraph cluster_4 {
    label = "Github Repository"
    "engineersmy/event-backup"
  }

  "Event Backup API" ->  "engineersmy/event-backup" [ltail=cluster_0_4,lhead=cluster_4, label="Events created are commited to Github Repo as backup"]

  "gRPC Server Photo" -> "gRPC Gateway" [ltail=cluster_0, lhead=cluster_1, label = "Expose gRPC Service as HTTP Calls"]
  "gRPC Gateway" -> "Vue + Vuex" [ltail=cluster_1, lhead=cluster_2, label = "Response"]
  "Vue + Vuex" -> "gRPC Gateway" [ltail=cluster_2,lhead=cluster_1, label = "Request"]
}
```