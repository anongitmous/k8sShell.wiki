Make sure to somewhere indicate that when objects are piped into a cmdlet, kubecfg, ctx, and/or namespace for the cmdlet will be ignored because what will be used is the kubecfg, ctx, and/or namespace of each object piped in.  

# Namespaced All
>[-FieldSelector \<String>]  
>[-LabelSelector \<String>]  
>[-Timeout \<Int32>]  
>[-Watch <Mtf.Kubernetes.Transformers.StringToWatchEvent.WatchEvent>]  
>[-ResultSize \<Int32>]  
>[-AsJson]  
>[-NoNulls]  
>[-ShowStructure]  
>[-Context \<String>]  
>[-Namespace \<String>]  
>[-KubeConfig \<String>]  
>[-Filter \<String>]  

# Non-Namespaced All
>[-FieldSelector \<String>]  
>[-LabelSelector \<String>]  
>[-Timeout \<Int32>]  
>[-Watch <Mtf.Kubernetes.Transformers.StringToWatchEvent.WatchEvent>]  
>[-ResultSize \<Int32>]  
>[-AsJson]  
>[-NoNulls]  
>[-ShowStructure]  
>[-Context \<String>]  
>[-KubeConfig \<String>]  
>[-Filter \<String>]  

# Remove
>[-DryRun \<Mtf.Kubernetes.K8sWrapperCommon.DryRun>]  
>[-GracePeriod \<Int32>]  
>[-PropagationPolicy \<Mtf.Kubernetes.K8sWrapperCommon.PropagationPolicy>]  
>[-Quiet]  
>[-Context \<String>]  
>[-ClusterConfigKey \<String>]  
>[-KubeConfig \<String>]  
