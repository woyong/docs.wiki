    POST /qiniu/uptoken

**请求参数**
@api_view(['POST', ])
@permission_classes((IsAuthenticated, ))
def qiniu_uptoken(request):
    auth = request.META.get('HTTP_AUTHORIZATION', b'')
    cb_url = request.DATA.get('url')
    cb_body = request.DATA.get('body')
    policy = qiniu.rs.PutPolicy('ss-gallery')
    policy.callbackUrl = cb_url
    policy.callbackBody = '%s&%s=%s' %(cb_body, settings.QINIU_CONFIG_FNS_TOKEN_PARAM, auth)
    uptoken = policy.token()
    return Response(uptoken, status=status.HTTP_200_OK)