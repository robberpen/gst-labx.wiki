# gst-pipeline-app.c resolution change support.

Status change timing.
```
export GST_PLAY_DUR=10
export GST_READY_DUR=2
export GST_ROUND=1440
```
Enable dot
```
export GST_DEBUG_DUMP_DOT_DIR=/data/dot
```
Resolution change support in **Capsfiler** element

For multi Capsfilter
1. Just set suffix of GST_CAP_NAME as '%'
1. Set suffix of @name property of capsfilter with digtal from [0-9]

```
# element capfilter's name must be "Cap1", "Cap2", "Cap3" ..
# export GST_CAP_NAME=Cap%
export GST_CAP_TOGGLE=1
export GST_CAP_NAME=CAP0
export GST_CAP1="video/x-raw(memory:GBM),format=NV12,width=1920,height=1080,framerate=30/1"
export GST_CAP2="video/x-raw(memory:GBM),format=NV12,width=1280,height=720,framerate=30/1"
```

For impelment resolution key founction

```c
/*
 * Tested example:
 * export GST_CAP_TOGGLE=1
 * export GST_CAP_NAME=capname
 * export GST_CAP1="video/x-raw, width=480, height=320"
 * export GST_CAP2="video/x-raw, width=480, height=480"
 * ./gst-test videotestsrc ! capsfilter caps="video/x-raw, width=480, height=320" name="capname" ! autovideosink
 *
 * For multi Capsfilter:
 *  1. Just set suffix of GST_CAP_NAME as '%'
 *  2. Set suffix of @name property of capsfilter with digtal from [0-9]
 * export GST_CAP_TOGGLE=1
 * export GST_CAP_NAME=Cap%
 * export GST_CAP1="video/x-raw, width=480, height=320"
 * export GST_CAP2="video/x-raw, width=480, height=480"
 * ./gst-test videotestsrc ! capsfilter caps="video/x-raw, width=480, height=320" name="Cap2" ! autovideosink
 */
static void toggle_capfiler(GstElement *pipeline)
{
    static int index;
    gchar *cap_toggle, *cap_name, *cap1, *cap2;
    g_print ("PTM %s %d\n", __FUNCTION__, __LINE__);
    if ((cap_toggle = getenv("GST_CAP_TOGGLE")) == NULL)
        return;
    if (atoi(cap_toggle) != 1)
        return;
    if ((cap_name = getenv("GST_CAP_NAME")) == NULL)
        return;
    if ((cap1 = getenv("GST_CAP1")) == NULL)
        return;
    if ((cap2 = getenv("GST_CAP2")) == NULL)
        return;

    /* Parsing capsfilter eg: capsfilter caps="video/x-raw, width=480, height=320" name="Cap2" */
    if (cap_name[strlen(cap_name) - 1] == '%') {
        char *cn;
        unsigned char n;
        cn = strdup(cap_name);

        for (n = 0x30; n < 0x39; n++) {
            /* case in name=Cap1 name=Cap2 ... name=Cap9 */
            cn[strlen(cap_name) - 1] = n;
            g_printerr("%s %d: %d, %s %s %s %s\n", __FUNCTION__, __LINE__, index, cap_toggle, cn, cap1, cap2);
            debug_resolution_scaling(pipeline, cn, index ? cap1:cap2);
        }
        free(cn);
    } else {
        g_printerr("%s %d: %d, %s %s %s %s\n", __FUNCTION__, __LINE__, index, cap_toggle, cap_name, cap1, cap2);
        debug_resolution_scaling(pipeline, cap_name, index ? cap1:cap2);
    }
    index = !index;

    return;
}


```
