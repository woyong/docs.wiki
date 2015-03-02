    POST /user/moment/pic
    Authorization: Bearer <Token>

*请求参数*

| 参数名 | 类型 | 描述 |  
| ----- | ----------------- | ------------------- |  
| ids | string | 设备集合, 多个设备username以','隔开 |  
| desc | string | moment描述 |  
| slug | string | **required.** moment 唯一标识 |  
| photo | string | **required.** moment图片key集合, 多个key以','隔开|  
| audio | string | moment 语音描述, 目前只支持一个 |  
| source | int | moment来源, (1.代表android客户端, 2.代表ios客户端, 3. 代表微信) |


返回值，解析成对象：NetStatus{
    status_code=201,
    detail='success.'
}: NetPushMoment{
    id=38624,
    dbId=0,
    created=1425284476,
    author=BaseData{
        mBaseDataType=0,
        isSelected=false,
        isApplyType=false,
        mApplyList=[
            
        ],
        created=0,
        confirm_url='null'
    }: Author{
        username='woyong',
        display_name='贾我勇',
        remark='',
        avatar='http: //ss-gallery.qiniudn.com/e5558e876f3f1e4bd449a56a24900ce6a6d2aecc?e=1456820476&token=tLAJGAcAg9qyYO9eE4uD1iqanrdlqhXUUCw-hwS-: lHXrILfmJ9pbw1R16adHCokB1Zk=',
        email='null',
        mobile='',
        voip=null,
        is_device=false,
        is_binding=false,
        media_number=0,
        role=null,
        device=null
    },
    media=[
        Media{
            dbId=0,
            id=150934,
            type=0,
            status=0,
            size=0,
            photo=PhotoMetadata{
                dbId=0,
                id=148961,
                width=0,
                height=0,
                timestamp='',
                src='null',
                thumb='null',
                small_thumb='null',
                qiniu_origin='http: //ss-gallery.qiniudn.com/ea3dddfd96c94f8d2e0f8e2edf42d9e6?imageView2/1&e=1425889276&token=tLAJGAcAg9qyYO9eE4uD1iqanrdlqhXUUCw-hwS-: AF4pYUY4COVXYQp8zaTQtWgpTWY=',
                qiniu_thumb='http: //ss-gallery.qiniudn.com/ea3dddfd96c94f8d2e0f8e2edf42d9e6_512x512?imageView2/1&e=1425889276&token=tLAJGAcAg9qyYO9eE4uD1iqanrdlqhXUUCw-hwS-: MN9i7Qhfs4c646Z5041xGcEDSkY=',
                qiniu_small_thumb='http: //ss-gallery.qiniudn.com/ea3dddfd96c94f8d2e0f8e2edf42d9e6_256x256?imageView2/1&e=1425889276&token=tLAJGAcAg9qyYO9eE4uD1iqanrdlqhXUUCw-hwS-: __Ra3QYa3-uwug-yr9qYQRSCvXE='
            },
            video=null,
            audio=null
        }
    ],
    desc='',
    reviews=[
        
    ],
    devices=[
        BaseData{
            mBaseDataType=0,
            isSelected=false,
            isApplyType=false,
            mApplyList=[
                
            ],
            created=0,
            confirm_url='null'
        }: Author{
            username='Nexus7',
            display_name='Nexus7',
            remark='',
            avatar='',
            email='Nexus7@songshuyun.com',
            mobile='',
            voip=CCPAccount{
                dbId='0',
                voip='null',
                voippwd='null',
                subaccount='null',
                subtoken='null'
            },
            is_device=true,
            is_binding=false,
            media_number=19,
            role=Role{
                name='null',
                type=0,
                flag=0
            },
            device=Device{
                id=0,
                sn='null',
                imei='null',
                sqr_no='Nexus7'
            }
        }
    ],
    isVote=false
}