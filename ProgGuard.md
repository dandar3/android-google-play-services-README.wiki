# WORK IN PROGRESS

If you're using ProGuard, although each Google Play Services library may come with it's own config file, you will have to add the configuration below to your own app `/proguard-project.txt` to avoid errors listed below.

<pre>
# "can't find referenced class org.apache.http.*"
# Copy "android-sdk\platforms\android-25\optional\org.apache.http.legacy.jar" to your "libs" folder or
-dontwarn org.apache.http.**
</pre>

<pre>Proguard returned with error code 1. See console
Warning: com.google.android.gms.internal.zzal: can't find superclass or interface org.apache.http.client.methods.HttpEntityEnclosingRequestBase
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.Header
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.Header
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.HttpEntity
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.HttpResponse
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.StatusLine
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.impl.cookie.DateUtils
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.impl.cookie.DateUtils
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.Header
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.Header
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.HttpEntity
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.HttpEntity
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.HttpEntity
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.HttpResponse
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.HttpResponse
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.HttpResponse
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.StatusLine
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.HttpEntity
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.Header
Warning: com.google.android.gms.internal.zzad: can't find referenced class org.apache.http.Header
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.HttpClient
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpDelete
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpEntityEnclosingRequestBase
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpGet
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpHead
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpOptions
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpPost
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpPut
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpRequestBase
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpTrace
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpUriRequest
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.entity.ByteArrayEntity
Warning: com.google.android.gms.internal.zzak: can't find referenced method 'void addHeader(java.lang.String,java.lang.String)' in program class com.google.android.gms.internal.zzal
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpDelete
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpEntityEnclosingRequestBase
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpGet
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpHead
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpOptions
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpPost
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpPost
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpPut
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpPut
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpTrace
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.entity.ByteArrayEntity
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.HttpClient
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpUriRequest
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpUriRequest
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.HttpClient
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.HttpClient
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpUriRequest
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpUriRequest
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.HttpResponse
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.HttpResponse
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpEntityEnclosingRequestBase
Warning: com.google.android.gms.internal.zzak: can't find referenced class org.apache.http.client.methods.HttpEntityEnclosingRequestBase
Warning: com.google.android.gms.internal.zzal: can't find referenced class org.apache.http.client.methods.HttpEntityEnclosingRequestBase
Warning: com.google.android.gms.internal.zzal: can't find referenced method 'void setURI(java.net.URI)' in program class com.google.android.gms.internal.zzal
Warning: com.google.android.gms.internal.zzal: can't find referenced class org.apache.http.client.methods.HttpEntityEnclosingRequestBase
Warning: com.google.android.gms.internal.zzam: can't find referenced class org.apache.http.impl.cookie.DateParseException
Warning: com.google.android.gms.internal.zzam: can't find referenced class org.apache.http.impl.cookie.DateUtils
Warning: com.google.android.gms.internal.zzam: can't find referenced class org.apache.http.impl.cookie.DateUtils
Warning: com.google.android.gms.internal.zzan: can't find referenced class org.apache.http.HttpResponse
Warning: com.google.android.gms.internal.zzan: can't find referenced class org.apache.http.HttpResponse
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.ProtocolVersion
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.StatusLine
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.entity.BasicHttpEntity
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.message.BasicHeader
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.message.BasicHttpResponse
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.message.BasicStatusLine
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.ProtocolVersion
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.entity.BasicHttpEntity
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.entity.BasicHttpEntity
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.entity.BasicHttpEntity
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.entity.BasicHttpEntity
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.entity.BasicHttpEntity
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.message.BasicHeader
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.message.BasicHttpResponse
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.message.BasicHttpResponse
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.message.BasicHttpResponse
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.message.BasicStatusLine
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.StatusLine
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.HttpResponse
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.HttpResponse
Warning: com.google.android.gms.internal.zzao: can't find referenced class org.apache.http.HttpEntity
Warning: com.google.android.gms.internal.zzas: can't find referenced class android.net.http.AndroidHttpClient
Warning: com.google.android.gms.internal.zzas: can't find referenced class android.net.http.AndroidHttpClient
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzc: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement$Event
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement$Param
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement$UserProperty
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.firebase.messaging.zzd: can't find referenced class com.google.android.gms.measurement.AppMeasurement
Warning: com.google.protobuf.zze: can't find referenced class sun.misc.Unsafe
Warning: com.google.protobuf.zze: can't find referenced class sun.misc.Unsafe
Warning: com.google.protobuf.zze: can't find referenced class sun.misc.Unsafe
Warning: com.google.protobuf.zze: can't find referenced class sun.misc.Unsafe
Warning: com.google.protobuf.zze: can't find referenced class sun.misc.Unsafe
Warning: com.google.protobuf.zze$zza: can't find referenced class sun.misc.Unsafe
Warning: com.google.protobuf.zze$zzb: can't find referenced class sun.misc.Unsafe
Warning: com.google.protobuf.zze$zzc: can't find referenced class sun.misc.Unsafe
Warning: com.google.protobuf.zze$zzd: can't find referenced class sun.misc.Unsafe
Warning: com.google.protobuf.zze$zzd: can't find referenced class sun.misc.Unsafe
Warning: com.google.protobuf.zzf: can't find referenced class sun.misc.Unsafe
Warning: com.google.protobuf.zzf: can't find referenced class sun.misc.Unsafe
Warning: there were 111 unresolved references to classes or interfaces.
         You may need to add missing library jars or update their versions.
         If your code works fine without the missing classes, you can suppress
         the warnings with '-dontwarn' options.
         (http://proguard.sourceforge.net/manual/troubleshooting.html#unresolvedclass)
Warning: there were 3 unresolved references to program class members.
         Your input classes appear to be inconsistent.
         You may need to recompile the code.
         (http://proguard.sourceforge.net/manual/troubleshooting.html#unresolvedprogramclassmember)
</pre>