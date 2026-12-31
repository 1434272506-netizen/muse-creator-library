[返回目录](README.md)

# 提示词工程

## 01　把一句动作拆成分镜

```text
把我提供的动作描述拆成一段 5 秒的人像拍摄提示词。先确定视线落点，然后按眼睛、下巴、头发三个部位的启动次序写动作。保留首帧现有的脸型、光源和相机位置。每个时间段只写一个主要变化，最后留半秒停稳。只输出可直接粘贴的中文视频提示词。
```

整合版 · [参考写法](https://github.com/jiapoai/muse-video/blob/ea0bf0dd451b858e1d4ec9caa43e3186440f1c8c/README.md)

## 02　分配多张参考图的作用

```text
读我上传的素材。第一张只确定成年角色的面部和发型，第二张只确定服装面料、版型和鞋包，第三张只确定场景与机位。先找三张图互相冲突的地方，再按上述优先级解决。写出一条 9:16 全身定妆提示词和一条 8 秒转身视频提示词。缺少哪张图就明确说出，不臆造附件。
```

整合版 · [参考写法](https://github.com/hiloshey-max/muse-fashion/blob/b203fb8c7bcf36cab22841a31f0aace03f39e95c/README.md)

## 03　固定商品外观

```text
请根据商品参考图整理一条 9 秒视频指令。只写看得见的颜色、轮廓、材质、开口位置和包装比例，不猜成分、售价和功效。依次安排材质微距、手部使用、全貌停留三个镜头。每镜写明光源方向、相机移动和动作结束位置。所有镜头沿用相同外观描述，禁止多生成配件或虚构品牌文字。
```

整合版 · [参考写法](https://github.com/pandaAIGC/awesome-muse-video-prompts/blob/3c948f6671b757ffbbc2ab2c1fcedf3e2acec8bb/README.md)

## 04　修改换装穿帮的提示词

```text
请检查我的换装提示词，把服装切换安排在一次完整遮挡或一次背身停顿中。二选一。保留切换前后的相机高度、人物落脚点、头部朝向和背景线。删去互相冲突的转场要求，输出修改后的完整提示词，并用一句话指出唯一的切换时机。
```

整合版 · [参考写法](https://github.com/saurabhjha05/Meta-Muse2-Skill/blob/3fbd47588004269669899e73f09d6cb0fc15f97d/README.md)

## 05　长片逐段衔接

```text
将我的故事拆成六段，每段约 10 秒。每段写清开场状态、主要动作、最后半秒停留的画面。逐段确认谁拿着道具、面朝何处、光从哪边来。下一段的初始状态必须沿用上一段结尾。新人物或道具首次出现时写出入画动作。输出六条可独立使用的中文视频提示词。
```

整合版 · [参考写法](https://github.com/Tbiny/muse-long-video/blob/a68b7a471be1caef4f73ff07038ce3c21396b147/README.md)

## 06　多镜头保持同一张脸

```text
根据定妆照与上一镜末帧重写下一镜。脸、发型、服装由定妆照决定，末帧只约束身体朝向、手部位置、步态和道具状态。如果两图冲突，保留定妆照身份，重新衔接动作。只给我一段可独立提交的提示词，明确从哪一个动作开始。
```

整合版 · [参考写法](https://github.com/xiaomiiphonegood-jpg/muse-video-crew/blob/5a98a0e6187fd7da997cf45b9fef9b4c8762ba9a/README.md)

## 07　消除提示词中的冲突

```text
只修改下列提示词中相互冲突的要求。逐项检查固定机位与环绕、连续镜头与硬切、正常速度与慢放、有人声与无声、总时长与分段长度。以我的主体动作和最终画幅为优先，保留不冲突的细节。先列出不超过三处关键冲突，然后输出一条精简后的完整提示词。
```

整合版 · [参考写法](https://github.com/woker-wk/muse-video-prompt/blob/e5558b611fd9698508e78449f06752fba7fe5bec/README.md)

## 08　对照原词和输出做单项修正

```text
我会提供原提示词与生成视频。对照开头、动作转折点和最后一帧，分别记录画面实际出现的动作及与原词的偏差。只挑最影响观感的一处问题，保留其他句子，改写一个动作或一个机位要求，给出下一轮完整提示词。没有看到视频时写待核，不推断画面。
```

整合版 · [参考写法](https://github.com/masonmosen/muse-video-prompt-skill/blob/fa972597fb282f396078c84d54709ec4e88291e5/README.md)

## 09　一眨眼·眨眼换装

```text
【画幅与时长】竖屏9:16，全片8秒。转场变装：人物以参考图为准，长相、发型全片一致，服装在眨眼瞬间切换。场景：卧室全身镜前，简约背景。光线：明亮柔光，前后一致。运镜：固定机位，镜头不动，靠眨眼完成转场。分镜：0-3秒穿家居服对镜头微笑，缓缓闭眼；4-5秒睁眼瞬间服装切换为晚礼服，背景灯光变暖；6-8秒提起裙摆转圈，优雅定格。风格：惊艳变装质感，干净利落。声音：轻快音乐、眨眼音效、裙摆声。【镜头参数】镜头用35mm f/1.8定焦，浅景深，固定机位，镜头不动，靠眨眼完成转场。机位全程固定，人物居中，切换点前后机位不动，景别在中景、近景、特写之间切换，切换点落在动作完成的瞬间。【灯光布置】灯光以明亮柔光，前后一致为基调。主光固定在人物正前方45度，切换前后光位与色温保持一致，背景光不变，避免换装瞬间明暗跳变。【色调与声音】色调惊艳变装质感，干净利落；胶片质感，切换前后色调统一，饱和度适中，定格帧锐度略高。声音分层：环境音与动作音以轻快音乐、眨眼音效、裙摆声打底，动作音贴合每个分镜，音乐卡点音效配合切换瞬间，音乐节奏与动作同步；无对白，情绪全靠画面与音乐推进。【避免项】避免换脸、转场穿帮、服装残影、肢体畸形、手指异常、画面闪烁、水印、字幕、背景跳变、人物重影、表情僵硬、切换生硬，全片同一人物、同一服装、同一场景，不跳变、不闪烁。
```

[原词 · MP077](https://github.com/aprilwu1988/muse-video-prompts-plus/blob/dfcb7cc4d463cc82e5dc034c9dd6d351ad5fc6a9/prompts.json)

## 10　回眸一转·转身换装

```text
【画幅与时长】竖屏9:16，全片8秒。转场变装：人物以参考图为准，长相、发型全片一致，服装在转身瞬间切换。场景：空旷客厅，纯色背景墙。光线：明亮柔光，前后一致。运镜：固定机位，转身遮挡完成切换。分镜：0-3秒穿白T牛仔裤背对镜头，缓慢转身；4-5秒转身到侧面瞬间服装切换为红色礼服；6-8秒正面回眸，长发甩动，礼服裙摆定格。风格：利落变装质感，高对比。声音：转身音效、轻快音乐。【镜头参数】镜头用35mm f/1.8定焦，浅景深，固定机位，转身遮挡完成切换。机位全程固定，人物居中，切换点前后机位不动，景别在中景、近景、特写之间切换，切换点落在动作完成的瞬间。【灯光布置】灯光以明亮柔光，前后一致为基调。主光固定在人物正前方45度，切换前后光位与色温保持一致，背景光不变，避免换装瞬间明暗跳变。【色调与声音】色调利落变装质感，高对比；胶片质感，切换前后色调统一，饱和度适中，定格帧锐度略高。声音分层：环境音与动作音以转身音效、轻快音乐打底，动作音贴合每个分镜，音乐卡点音效配合切换瞬间，音乐节奏与动作同步；无对白，情绪全靠画面与音乐推进。【避免项】避免换脸、转场穿帮、服装残影、肢体畸形、手指异常、画面闪烁、水印、字幕、背景跳变、人物重影、表情僵硬、切换生硬，全片同一人物、同一服装、同一场景，不跳变、不闪烁。
```

[原词 · MP078](https://github.com/aprilwu1988/muse-video-prompts-plus/blob/dfcb7cc4d463cc82e5dc034c9dd6d351ad5fc6a9/prompts.json)

## 11　镜中换装·镜子换装

```text
【画幅与时长】竖屏9:16，全片8秒。转场变装：人物以参考图为准，长相、发型全片一致，服装在镜面切换瞬间改变。场景：梳妆台大镜子前，暖光氛围。光线：梳妆灯暖黄，前后一致。运镜：固定机位，镜面反射完成转场。分镜：0-3秒镜中穿睡衣，对镜整理头发；4-5秒手掌遮住镜面再移开，镜中人已换上职业套装；6-8秒镜中人自信一笑，转身走出画面。风格：魔术变装质感，暖调柔光。声音：轻快音乐、镜面音效。【镜头参数】镜头用35mm f/1.8定焦，浅景深，固定机位，镜面反射完成转场。机位全程固定，人物居中，切换点前后机位不动，景别在中景、近景、特写之间切换，切换点落在动作完成的瞬间。【灯光布置】灯光以梳妆灯暖黄，前后一致为基调。主光固定在人物正前方45度，切换前后光位与色温保持一致，背景光不变，避免换装瞬间明暗跳变。【色调与声音】色调魔术变装质感，暖调柔光；胶片质感，切换前后色调统一，饱和度适中，定格帧锐度略高。声音分层：环境音与动作音以轻快音乐、镜面音效打底，动作音贴合每个分镜，音乐卡点音效配合切换瞬间，音乐节奏与动作同步；无对白，情绪全靠画面与音乐推进。【避免项】避免换脸、转场穿帮、服装残影、肢体畸形、手指异常、画面闪烁、水印、字幕、背景跳变、人物重影、表情僵硬、切换生硬，全片同一人物、同一服装、同一场景，不跳变、不闪烁。
```

[原词 · MP079](https://github.com/aprilwu1988/muse-video-prompts-plus/blob/dfcb7cc4d463cc82e5dc034c9dd6d351ad5fc6a9/prompts.json)

## 12　跃起变身·跳切换装

```text
【画幅与时长】竖屏9:16，全片8秒。转场变装：人物以参考图为准，长相、发型全片一致，服装在跳起落下瞬间切换。场景：客厅空地，简约背景。光线：明亮柔光，前后一致。运镜：固定机位，跳跃最高点切换。分镜：0-3秒穿运动装原地蓄势，屈膝准备；4-5秒纵身跃起，空中服装切换为潮流街头装；6-8秒稳稳落地，摆出酷帅姿势定格。风格：动感变装质感，节奏明快。声音：跳跃音效、落地鼓点、轻快音乐。【镜头参数】镜头用35mm f/1.8定焦，浅景深，固定机位，跳跃最高点切换。机位全程固定，人物居中，切换点前后机位不动，景别在中景、近景、特写之间切换，切换点落在动作完成的瞬间。【灯光布置】灯光以明亮柔光，前后一致为基调。主光固定在人物正前方45度，切换前后光位与色温保持一致，背景光不变，避免换装瞬间明暗跳变。【色调与声音】色调动感变装质感，节奏明快；胶片质感，切换前后色调统一，饱和度适中，定格帧锐度略高。声音分层：环境音与动作音以跳跃音效、落地鼓点、轻快音乐打底，动作音贴合每个分镜，音乐卡点音效配合切换瞬间，音乐节奏与动作同步；无对白，情绪全靠画面与音乐推进。【避免项】避免换脸、转场穿帮、服装残影、肢体畸形、手指异常、画面闪烁、水印、字幕、背景跳变、人物重影、表情僵硬、切换生硬，全片同一人物、同一服装、同一场景，不跳变、不闪烁。
```

[原词 · MP080](https://github.com/aprilwu1988/muse-video-prompts-plus/blob/dfcb7cc4d463cc82e5dc034c9dd6d351ad5fc6a9/prompts.json)

## 13　帽子一变·帽子戏法

```text
【画幅与时长】竖屏9:16，全片8秒。转场变装：人物以参考图为准，长相、发型全片一致，服装在帽子遮挡瞬间切换。场景：街头咖啡馆外，阳光明媚。光线：午后暖阳，前后一致。运镜：固定机位，帽子遮挡完成切换。分镜：0-3秒穿休闲装戴棒球帽，对镜头微笑；4-5秒摘下帽子遮住脸再戴上，服装切换为复古风衣；6-8秒压低帽檐回眸，风衣衣摆飘动定格。风格：复古变装质感，暖金色调。声音：轻快音乐、帽子音效。【镜头参数】镜头用35mm f/1.8定焦，浅景深，固定机位，帽子遮挡完成切换。机位全程固定，人物居中，切换点前后机位不动，景别在中景、近景、特写之间切换，切换点落在动作完成的瞬间。【灯光布置】灯光以午后暖阳，前后一致为基调。主光固定在人物正前方45度，切换前后光位与色温保持一致，背景光不变，避免换装瞬间明暗跳变。【色调与声音】色调复古变装质感，暖金色调；胶片质感，切换前后色调统一，饱和度适中，定格帧锐度略高。声音分层：环境音与动作音以轻快音乐、帽子音效打底，动作音贴合每个分镜，音乐卡点音效配合切换瞬间，音乐节奏与动作同步；无对白，情绪全靠画面与音乐推进。【避免项】避免换脸、转场穿帮、服装残影、肢体畸形、手指异常、画面闪烁、水印、字幕、背景跳变、人物重影、表情僵硬、切换生硬，全片同一人物、同一服装、同一场景，不跳变、不闪烁。
```

[原词 · MP081](https://github.com/aprilwu1988/muse-video-prompts-plus/blob/dfcb7cc4d463cc82e5dc034c9dd6d351ad5fc6a9/prompts.json)

## 14　伞下变装·雨伞开合

```text
【画幅与时长】竖屏9:16，全片8秒。转场变装：人物以参考图为准，长相、发型全片一致，服装在雨伞开合瞬间切换。场景：雨后街头，石板路、暖黄路灯。光线：雨后柔光，路灯暖黄。运镜：固定机位，伞面遮挡完成切换。分镜：0-3秒穿雨衣撑透明伞站在雨中；4-5秒收起雨伞遮住全身再撑开，服装切换为碎花长裙；6-8秒撑伞雨中转身，长裙飘动，雨滴晶莹定格。风格：浪漫变装质感，冷暖对比。声音：雨声、伞面开合声、轻柔音乐。【镜头参数】镜头用35mm f/1.8定焦，浅景深，固定机位，伞面遮挡完成切换。机位全程固定，人物居中，切换点前后机位不动，景别在中景、近景、特写之间切换，切换点落在动作完成的瞬间。【灯光布置】灯光以雨后柔光，路灯暖黄为基调。主光固定在人物正前方45度，切换前后光位与色温保持一致，背景光不变，避免换装瞬间明暗跳变。【色调与声音】色调浪漫变装质感，冷暖对比；胶片质感，切换前后色调统一，饱和度适中，定格帧锐度略高。声音分层：环境音与动作音以雨声、伞面开合声、轻柔音乐打底，动作音贴合每个分镜，音乐卡点音效配合切换瞬间，音乐节奏与动作同步；无对白，情绪全靠画面与音乐推进。【避免项】避免换脸、转场穿帮、服装残影、肢体畸形、手指异常、画面闪烁、水印、字幕、背景跳变、人物重影、表情僵硬、切换生硬，全片同一人物、同一服装、同一场景，不跳变、不闪烁。
```

[原词 · MP082](https://github.com/aprilwu1988/muse-video-prompts-plus/blob/dfcb7cc4d463cc82e5dc034c9dd6d351ad5fc6a9/prompts.json)

## 15　一门两世界·推门穿越

```text
【画幅与时长】竖屏9:16，全片8秒。转场变装：人物以参考图为准，长相、发型全片一致，服装在推门瞬间切换。场景：老宅木门前，门内暖光、门外庭院。光线：门内暖黄，门外明亮日光。运镜：固定机位，推门动作完成切换。分镜：0-3秒穿家居服站在门内，手搭门把；4-5秒推开木门跨出，门外服装切换为户外登山装；6-8秒站在庭院阳光下，张开双臂迎接阳光定格。风格：穿越变装质感，光影对比强烈。声音：推门吱呀声、鸟鸣、轻快音乐。【镜头参数】镜头用35mm f/1.8定焦，浅景深，固定机位，推门动作完成切换。机位全程固定，人物居中，切换点前后机位不动。【灯光布置】灯光以门内暖黄，门外明亮日光为基调。主光固定在人物正前方45度，切换前后光位与色温保持一致，背景光不变，避免换装瞬间明暗跳变。【色调与声音】色调穿越变装质感，光影对比强烈；胶片质感，切换前后色调统一，饱和度适中，定格帧锐度略高。声音分层：环境音与动作音以推门吱呀声、鸟鸣、轻快音乐打底，动作音贴合每个分镜，音乐卡点音效配合切换瞬间，音乐节奏与动作同步；无对白，情绪全靠画面与音乐推进。【避免项】避免换脸、转场穿帮、服装残影、肢体畸形、手指异常、画面闪烁、水印、字幕、背景跳变、人物重影、表情僵硬、切换生硬，全片同一人物、同一服装、同一场景，不跳变、不闪烁。
```

[原词 · MP083](https://github.com/aprilwu1988/muse-video-prompts-plus/blob/dfcb7cc4d463cc82e5dc034c9dd6d351ad5fc6a9/prompts.json)

## 16　四季一瞬·换季换装

```text
【画幅与时长】竖屏9:16，全片10秒。转场变装：人物以参考图为准，长相、发型全片一致，服装随季节切换。场景：同一阳台，背景四季轮换。光线：随季节变化，春暖、夏明、秋金、冬冷。运镜：固定机位，季节切换完成转场。分镜：0-2秒春装站在阳台，樱花飘落；3-5秒夏装白裙，海风拂面；6-7秒秋装风衣，落叶纷飞；8-10秒冬装毛呢大衣，雪花轻落，回眸微笑定格。风格：四季变装质感，色彩随季流转。声音：四季环境音、轻柔音乐。【镜头参数】镜头用35mm f/1.8定焦，浅景深，固定机位，季节切换完成转场。机位全程固定，人物居中，切换点前后机位不动。【灯光布置】灯光以随季节变化，春暖、夏明、秋金、冬冷为基调。主光固定在人物正前方45度，切换前后光位与色温保持一致，背景光不变，避免换装瞬间明暗跳变。【色调与声音】色调四季变装质感，色彩随季流转；胶片质感，切换前后色调统一，饱和度适中，定格帧锐度略高。声音分层：环境音与动作音以四季环境音、轻柔音乐打底，动作音贴合每个分镜，音乐卡点音效配合切换瞬间，音乐节奏与动作同步；无对白，情绪全靠画面与音乐推进。【避免项】避免换脸、转场穿帮、服装残影、肢体畸形、手指异常、画面闪烁、水印、字幕、背景跳变、人物重影、表情僵硬、切换生硬，全片同一人物、同一服装、同一场景，不跳变、不闪烁。
```

[原词 · MP084](https://github.com/aprilwu1988/muse-video-prompts-plus/blob/dfcb7cc4d463cc82e5dc034c9dd6d351ad5fc6a9/prompts.json)

## 17　同位低头动作衔接硬切变装

<a name="effect-01-126"></a>

**上游参考 · 视频封面**　手机变装转场（隐藏硬切）　[ 打开视频 ↗ ](https://video.twimg.com/amplify_video/2117459154411622400/vid/avc1/720x1280/yXTrUE4UDtC2k8Bt.mp4?tag=29)

<a href="https://video.twimg.com/amplify_video/2117459154411622400/vid/avc1/720x1280/yXTrUE4UDtC2k8Bt.mp4?tag=29"><img src="https://pbs.twimg.com/amplify_video_thumb/2117459154411622400/img/zVlxHcDSKwl_LTH-.jpg" width="420" alt="手机变装转场（隐藏硬切）"></a>

```text
八秒竖屏静音写实视频，固定平视中景。成年女性始终居中：前四秒在白光书房穿白衬衫缓慢低头。第四秒整硬切至暖光走廊，保持同角度低头并换穿酒红西装缓缓抬头。切点无闪白无渐变溶解，五官一致无配乐。
```

整合版 · [上游原词](https://github.com/apimodels/muse-video-prompts/blob/50529619391dc575fecd7ea5e4263ee179c703dc/prompts/transitions/MV127.md) · [参考视频](https://video.twimg.com/amplify_video/2117459154411622400/vid/avc1/720x1280/yXTrUE4UDtC2k8Bt.mp4?tag=29)

## 18　雨夜原片局部替换涂蜡风衣

<a name="effect-06-004"></a>

**上游参考 · 视频封面**　雨中只替换一件外套　[ 打开视频 ↗ ](https://research.meta.ai/media/visual-check-k8r4/s-bus/v1)

<a href="https://research.meta.ai/media/visual-check-k8r4/s-bus/v1"><img src="https://raw.githubusercontent.com/freebeatfit/awesome-muse-video-2-prompts/79964714522514837f807159050a3ca8a54192cb/previews/meta-night-bus.jpg" width="420" alt="雨中只替换一件外套"></a>

```text
八秒雨夜视频局部编辑，不续写，保留原片中景机位与原声。天桥路灯下，仅将原片成年男性外套换为参考图墨绿涂蜡风衣。前四秒直行至后四秒侧转均对齐原动作，风衣正背面剪裁连贯，雨珠沿衣面滑落反光，面容与内搭不变。
```

整合版 · [上游原词](https://github.com/freebeatfit/awesome-muse-video-2-prompts/blob/79964714522514837f807159050a3ca8a54192cb/data/prompts.json#L83) · [参考视频](https://research.meta.ai/media/visual-check-k8r4/s-bus/v1)

## 19　灰模预演转成年武者竹林跃落

<a name="effect-06-006"></a>

**上游参考 · 视频封面**　从三维预演到实景动作　[ 打开视频 ↗ ](https://research.meta.ai/media/visual-check-k8r4/c40/v1)

<a href="https://research.meta.ai/media/visual-check-k8r4/c40/v1"><img src="https://raw.githubusercontent.com/freebeatfit/awesome-muse-video-2-prompts/79964714522514837f807159050a3ca8a54192cb/previews/meta-cliff-dive.jpg" width="420" alt="从三维预演到实景动作"></a>

```text
全景，清晨林间丁达尔斜射光。以参考视频粗模动作为唯一骨骼约束，替换为青衣成年男子：前两秒踏上青石蓄力起跳，中间三秒腾空越过溪流，末两秒稳落竹筏激起水花。侧面低机位平移跟拍，严格锁定原运镜轨迹，禁止人物变形与多余剪切。
```

整合版 · [上游原词](https://github.com/freebeatfit/awesome-muse-video-2-prompts/blob/79964714522514837f807159050a3ca8a54192cb/data/prompts.json#L119) · [参考视频](https://research.meta.ai/media/visual-check-k8r4/c40/v1)

## 20　分镜图转黏土刺猬搬运松果

<a name="effect-06-010"></a>

**上游参考 · 视频封面**　六格分镜转黏土动画　[ 打开视频 ↗ ](https://research.meta.ai/media/visual-check-k8r4/c30-clay/v1)

<a href="https://research.meta.ai/media/visual-check-k8r4/c30-clay/v1"><img src="https://raw.githubusercontent.com/freebeatfit/awesome-muse-video-2-prompts/79964714522514837f807159050a3ca8a54192cb/previews/meta-storyboard-claymation.jpg" width="420" alt="六格分镜转黏土动画"></a>

```text
中景，暖黄台灯侧柔光。按参考四格分镜顺序生成黏土定格动画，保留泥塑指纹：前三秒小刺猬探出树洞，四至六秒推滚松果上木桥，七至九秒合力顶开碎石，末三秒抱果入洞。正面微俯固定机位按格切镜，保持低帧率抽帧感与体积恒定。
```

整合版 · [上游原词](https://github.com/freebeatfit/awesome-muse-video-2-prompts/blob/79964714522514837f807159050a3ca8a54192cb/data/prompts.json#L191) · [参考视频](https://research.meta.ai/media/visual-check-k8r4/c30-clay/v1)

## 21　首尾帧锁定露台跨季延时

<a name="effect-06-011"></a>

**上游参考 · 视频封面**　花园季节变化　[ 打开视频 ↗ ](https://research.meta.ai/media/visual-check-k8r4/c30-plot/v1)

<a href="https://research.meta.ai/media/visual-check-k8r4/c30-plot/v1"><img src="https://raw.githubusercontent.com/freebeatfit/awesome-muse-video-2-prompts/79964714522514837f807159050a3ca8a54192cb/previews/meta-garden-timelapse.jpg" width="420" alt="花园季节变化"></a>

```text
远景，昼夜交替自然光转春日暖阳。锁定图一深秋露台为首帧、图二初春繁花为尾帧：前八秒二楼窗内固定机位延时，落雪消融、藤蔓抽芽，木梯始终保留在原位。末两秒降至常速，嫩叶微晃。机位绝对静止，禁止墙体透视变形。
```

整合版 · [上游原词](https://github.com/freebeatfit/awesome-muse-video-2-prompts/blob/79964714522514837f807159050a3ca8a54192cb/data/prompts.json#L209) · [参考视频](https://research.meta.ai/media/visual-check-k8r4/c30-plot/v1)

## 22　双分屏剖面对比蒸笼与砂锅

<a name="effect-06-014"></a>

**上游参考 · 视频封面**　两种咖啡器具的剖面　[ 打开视频 ↗ ](https://raw.githubusercontent.com/meta-models/meta-model-cookbook/main/09_muse_image_video/02_stage_by_stage_explainer/assets/moka_vs_siphon.mp4)

<a href="https://raw.githubusercontent.com/meta-models/meta-model-cookbook/main/09_muse_image_video/02_stage_by_stage_explainer/assets/moka_vs_siphon.mp4"><img src="https://raw.githubusercontent.com/freebeatfit/awesome-muse-video-2-prompts/79964714522514837f807159050a3ca8a54192cb/previews/meta-moka-vs-siphon.jpg" width="420" alt="两种咖啡器具的剖面"></a>

```text
近景剖面，纯白背景均匀柔光。十二秒左右分屏无声动画，按三张阶段图依次演进：左屏竹笼与右屏砂锅同步加热，前四秒底水沸腾起泡，五至八秒左屏蒸汽穿孔直上、右屏热流沿壁回旋，末四秒食材熟化上色。正面平视固定机位，禁止出现文字与器壁闪烁。
```

整合版 · [上游原词](https://github.com/freebeatfit/awesome-muse-video-2-prompts/blob/79964714522514837f807159050a3ca8a54192cb/data/prompts.json#L263) · [参考视频](https://raw.githubusercontent.com/meta-models/meta-model-cookbook/main/09_muse_image_video/02_stage_by_stage_explainer/assets/moka_vs_siphon.mp4)

## 23　双图绑定书店长廊后退跟拍

<a name="effect-06-019"></a>

**上游参考 · 视频封面**　蓝调温室人像　[ 打开视频 ↗ ](https://v3b.fal.media/files/b/0ab694e9/7DdxfaCnzMTCLEfdneP-A_QgJTDtAp.mp4)

<a href="https://v3b.fal.media/files/b/0ab694e9/7DdxfaCnzMTCLEfdneP-A_QgJTDtAp.mp4"><img src="https://raw.githubusercontent.com/freebeatfit/awesome-muse-video-2-prompts/79964714522514837f807159050a3ca8a54192cb/previews/fal-greenhouse-walk.jpg" width="420" alt="蓝调温室人像"></a>

```text
七分身中景，黄昏天光混搭室内暖壁灯。用图一锁定成年男子面容与灰呢风衣，用图二锁定旧书店木长廊：前两秒他自深处稳步走来，三至六秒匀速前行并轻扶眼镜，伴木地板脚步声。正面机位同速后退跟拍框住大腿以上，保持五官与书架透视稳定。
```

整合版 · [上游原词](https://github.com/freebeatfit/awesome-muse-video-2-prompts/blob/79964714522514837f807159050a3ca8a54192cb/data/prompts.json#L353) · [参考视频](https://v3b.fal.media/files/b/0ab694e9/7DdxfaCnzMTCLEfdneP-A_QgJTDtAp.mp4)

## 24　单图锁角色原地转身动作表

<a name="effect-10-096"></a>

**上游参考 · 动态预览**　单角色六组循环动作　[ 打开视频 ↗ ](https://bibigpt-apps.chatvid.ai/awesome/muse-video-2/2134472889332089044-video.mp4)

<a href="https://bibigpt-apps.chatvid.ai/awesome/muse-video-2/2134472889332089044-video.mp4"><img src="https://bibigpt-apps.chatvid.ai/awesome/muse-video-2/2134472889332089044-preview.webp" width="420" alt="单角色六组循环动作"></a>

```text
全身景，浅灰影棚均匀柔光。单参考图锁定成年男皮匠络腮胡、皮围裙与卷袖衬衫：前六秒双臂下垂，小步原地匀速旋转三百六十度展示正侧背。七至九秒微倾挑眉显露好奇。末三秒站定微笑回正。正面平视固定机位，保持头身比与围裙绑带结构恒定。
```

整合版 · [上游原词](https://github.com/mofa-si/awesome-muse-video-2-videos/blob/eeebd54a2adc916d9917c69928726f57346d653b/data/collection.json#L2019) · [参考视频](https://bibigpt-apps.chatvid.ai/awesome/muse-video-2/2134472889332089044-video.mp4)

## 25　书本遮镜无缝换装实拍镜头

<a name="effect-10-126"></a>

**上游参考 · 动态预览**　手掌遮挡换装　[ 打开视频 ↗ ](https://bibigpt-apps.chatvid.ai/awesome/muse-video-2/chrisonss-495364.mp4)

<a href="https://bibigpt-apps.chatvid.ai/awesome/muse-video-2/chrisonss-495364.mp4"><img src="https://bibigpt-apps.chatvid.ai/awesome/muse-video-2/chrisonss-495364.webp" width="420" alt="手掌遮挡换装"></a>

```text
竖屏九秒保持单镜头观感，固定平视中景，午后书房柔和窗光。成年男子穿灰毛衣对镜微笑，第三秒举起硬壳书完全遮住镜头，第四秒移开书已换成深蓝挺括风衣并整理衣领。只在完全遮挡时隐藏一次切换，不变速，保持五官骨相、风衣织物质感与背景书架光影稳定一致。
```

整合版 · [上游原词](https://github.com/mofa-si/awesome-muse-video-2-videos/blob/eeebd54a2adc916d9917c69928726f57346d653b/data/collection.json#L2589) · [参考视频](https://bibigpt-apps.chatvid.ai/awesome/muse-video-2/chrisonss-495364.mp4)

## 26　挥杆击球冲镜硬切跨界滑翔

<a name="effect-11-007"></a>

**上游参考 · 视频封面**　发球切入太空　[ 打开视频 ↗ ](https://img.muse2video.ai/s_284i31521w2h3f/feed-16-tennis-serve-astronaut.f8d91bd10a.mp4)

<a href="https://img.muse2video.ai/s_284i31521w2h3f/feed-16-tennis-serve-astronaut.f8d91bd10a.mp4"><img src="https://raw.githubusercontent.com/Muse2Video/awesome-muse-video-2/d23a3a98bdd3a6fa498797b68355eb7a54e3aac5/images/center-court-serve.jpg" width="420" alt="发球切入太空"></a>

```text
横屏六秒匹配剪辑。首镜头晴日顺光，低机位中景，成年男子穿深蓝球衣在草坪挥杆，白球高速直冲填满画面。第三秒硬切深空硬光近景，同一颗白球沿同向在灰白月壤上方掠过探测车。固定机位无字幕，确保球体纹理与飞行速度前后严密一致。
```

整合版 · [上游原词](https://github.com/Muse2Video/awesome-muse-video-2/blob/d23a3a98bdd3a6fa498797b68355eb7a54e3aac5/data/prompts.json#L86) · [参考视频](https://img.muse2video.ai/s_284i31521w2h3f/feed-16-tennis-serve-astronaut.f8d91bd10a.mp4)

## 27　陶盘遮满镜头做隐藏硬切

<a name="effect-16-005"></a>

**上游参考 · 动态预览**　灯一遮，夜班开始　[ 打开视频 ↗ ](https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/wipe.mp4)

<a href="https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/wipe.mp4"><img src="https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/previews/wipe.gif" width="324" alt="灯一遮，夜班开始"></a>

```text
竖屏十二秒视频，固定中近景。前五秒白昼侧光下，三十四岁成年男陶艺师举大陶盘贴近镜头。第六秒盘底遮满画面做一次隐藏硬切。后六秒陶盘移开变为夜间暖灯，他拨动壁灯开关，仅留摩擦与开关声，画面稳定无闪烁无字幕。
```

整合版 · [上游原词](https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/cases/wipe.md) · [参考视频](https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/clips/wipe.mp4)

## 28　球遮窗光

<a name="effect-16-006"></a>

**上游参考 · 连续帧**　一杆打出日食　[ 打开视频 ↗ ](https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/eclipse.mp4)

<a href="https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/eclipse.mp4"><img src="https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/assets/eclipse-1.jpg" width="224" alt="一杆打出日食 · 1"></a> <a href="https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/eclipse.mp4"><img src="https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/assets/eclipse-2.jpg" width="224" alt="一杆打出日食 · 2"></a> <a href="https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/eclipse.mp4"><img src="https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/assets/eclipse-3.jpg" width="224" alt="一杆打出日食 · 3"></a>

```text
横屏 7 秒，低机位对准桌上的一盏小台灯。前 3 秒一只红球沿桌面从右滚入，第 4 秒从镜头与灯泡的连线上经过，短暂挡住亮点。后 3 秒球继续滚动，亮点重新出现。锁定曝光和球的直径，镜头保持静止。
```

整合版 · [上游原词](https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/cases/eclipse.md) · [参考视频](https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/clips/eclipse.mp4)

## 29　回正站稳

<a name="effect-16-010"></a>

**上游参考 · 连续帧**　天秤座的第二件盔甲　[ 打开视频 ↗ ](https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/armor.mp4)

<a href="https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/armor.mp4"><img src="https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/assets/armor-1.jpg" width="224" alt="天秤座的第二件盔甲 · 1"></a> <a href="https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/armor.mp4"><img src="https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/assets/armor-2.jpg" width="224" alt="天秤座的第二件盔甲 · 2"></a> <a href="https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/armor.mp4"><img src="https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/assets/armor-3.jpg" width="224" alt="天秤座的第二件盔甲 · 3"></a>

```text
6 秒，镜头从略微倾斜的中景开始，成年技师在工具架前扣上腰带。前 4 秒保持斜构图，最后 2 秒扣环合拢时相机缓慢滚转回水平。工具位置和服装颜色不变，画面只做旋转。
```

整合版 · [上游原词](https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/cases/armor.md) · [参考视频](https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/clips/armor.mp4)

## 30　碗山同弧

<a name="effect-16-019"></a>

**上游参考 · 连续帧**　云吞里的云　[ 打开视频 ↗ ](https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/wonton.mp4)

<a href="https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/wonton.mp4"><img src="https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/assets/wonton-1.jpg" width="224" alt="云吞里的云 · 1"></a> <a href="https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/wonton.mp4"><img src="https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/assets/wonton-2.jpg" width="224" alt="云吞里的云 · 2"></a> <a href="https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/wonton.mp4"><img src="https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/assets/wonton-3.jpg" width="224" alt="云吞里的云 · 3"></a>

```text
特写低机位贴近陶碗边缘，0-3秒镜头沿碗口弧线右移，3秒无缝接成远山山脊同弧度全景，3-7秒云影掠过山坡。弧线方向、光线色温和画面水平线保持稳定，无跳切感。
```

整合版 · [上游原词](https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/cases/wonton.md) · [参考视频](https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/clips/wonton.mp4)

## 31　蓝黄分工

<a name="effect-16-028"></a>

**上游参考 · 连续帧**　谁把洗碗工调去擦灶台了　[ 打开视频 ↗ ](https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/cloth.mp4)

<a href="https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/cloth.mp4"><img src="https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/assets/cloth-1.jpg" width="224" alt="谁把洗碗工调去擦灶台了 · 1"></a> <a href="https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/cloth.mp4"><img src="https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/assets/cloth-2.jpg" width="224" alt="谁把洗碗工调去擦灶台了 · 2"></a> <a href="https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/clips/cloth.mp4"><img src="https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/assets/cloth-3.jpg" width="224" alt="谁把洗碗工调去擦灶台了 · 3"></a>

```text
俯拍中景固定机位，蓝手套只搬运玻璃珠，黄夹子只夹取木片，0-6秒两者交替工作互不触碰，6-8秒分置左右停住。蓝黄边界清晰不串色，道具数量、形状和桌面位置稳定。
```

整合版 · [上游原词](https://github.com/Yeadon8888/awesome-muse-video/blob/8821da652cf3771742c35fa587672cf9314df6c7/cases/cloth.md) · [参考视频](https://raw.githubusercontent.com/Yeadon8888/awesome-muse-video/8821da652cf3771742c35fa587672cf9314df6c7/clips/cloth.mp4)

## 32　裂卡收尾

<a name="effect-21-000"></a>

**上游参考 · 对照图**　卡面演出 · 同模板的另两版，非测试片截图　[ 打开视频 ↗ ](https://github.com/matashiba-muse/ssr-gacha-prompt-template/blob/4b37c435373bdad647d40cac054e303fe01ad2b1/sample-tran-template-test.mp4)

<a href="https://github.com/matashiba-muse/ssr-gacha-prompt-template/blob/4b37c435373bdad647d40cac054e303fe01ad2b1/sample-tran-template-test.mp4"><img src="https://raw.githubusercontent.com/matashiba-muse/ssr-gacha-prompt-template/4b37c435373bdad647d40cac054e303fe01ad2b1/compare.jpg" width="650" alt="卡面演出 · 同模板的另两版，非测试片截图"></a>

```text
中景正面固定机位，成人举起空白纸卡遮住半脸，0-2秒卡面完全停住，2-4秒中央裂成两半向外打开，4-7秒人物眨眼并竖起拇指收尾。裂口边缘、手指数量和背景保持稳定。
```

整合版 · [上游模板](https://github.com/matashiba-muse/ssr-gacha-prompt-template/blob/4b37c435373bdad647d40cac054e303fe01ad2b1/template.md) · [参考视频](https://raw.githubusercontent.com/matashiba-muse/ssr-gacha-prompt-template/4b37c435373bdad647d40cac054e303fe01ad2b1/sample-tran-template-test.mp4)
