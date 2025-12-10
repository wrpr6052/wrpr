<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>모여봐요 동물의 숲: 동물 보호 캠페인</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 폰트 설정: Inter -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7fafc;
        }
        /* 미니게임 스타일 */
        #game-board {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            grid-template-rows: repeat(5, 1fr);
            width: 100%;
            height: 400px;
            max-width: 500px;
            margin: 0 auto;
            border: 4px solid #059669;
            background-color: #e0f2f1;
            border-radius: 1rem;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            overflow: hidden;
        }
        .game-cell {
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            cursor: pointer;
            transition: background-color 0.1s;
        }
        .harmful {
            animation: pulse 1.5s infinite;
        }
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        .game-cell:hover {
            background-color: rgba(0, 0, 0, 0.05);
        }
        /* 동물 탭 활성화 스타일 */
        .tab-btn.active {
            background-color: #059669;
            color: white;
            border-color: #059669;
        }
        /* 말풍선 스타일 */
        .bubble {
            position: relative;
            background: #ffffff;
            border-radius: .4em;
        }
        .bubble:after {
            content: '';
            position: absolute;
            left: 0;
            top: 50%;
            width: 0;
            height: 0;
            border: 10px solid transparent;
            border-right-color: #ffffff;
            border-left: 0;
            margin-top: -10px;
            margin-left: -10px;
        }
    </style>
</head>
<body class="text-gray-800">

    <!-- 헤더 / 네비게이션 -->
    <header class="bg-white shadow-lg sticky top-0 z-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex justify-between items-center">
            <!-- [LOGO] 로고 영역 -->
            <a href="#" class="flex items-center gap-3 group">
                <!-- 
                     [안내] 실제 로고 이미지가 있다면 아래 src 부분을 수정하세요. 
                     예: src="my_logo.png" 
                -->
                <div class="relative w-14 h-14 rounded-full overflow-hidden border-2 border-green-100 group-hover:border-green-500 transition duration-300 bg-green-50 flex items-center justify-center">
                   <!-- 임시 로고: 나무와 동물 이모지 조합 -->
                   <span class="text-3xl">🌳🦊</span>
                </div>
                <span class="text-xl sm:text-2xl font-bold text-green-700 group-hover:text-green-900 transition duration-300">
                    모여봐요 동물의 숲
                </span>
            </a>

            <div class="md:hidden">
                <button onclick="document.getElementById('mobile-menu').classList.toggle('hidden')" class="text-gray-600 focus:outline-none p-2">
                    <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                </button>
            </div>
            <nav class="hidden md:flex space-x-6">
                <a href="#about" class="text-gray-600 hover:text-green-600 font-medium py-2">단체 소개</a>
                <a href="#animals" class="text-gray-600 hover:text-green-600 font-medium py-2">멸종위기 동물</a>
                <a href="#game" class="text-gray-600 hover:text-green-600 font-medium py-2">미니 게임</a>
                <a href="#community" class="text-gray-600 hover:text-green-600 font-medium py-2">만남의 광장</a>
                <a href="#action" class="px-4 py-2 bg-green-600 hover:bg-green-700 text-white rounded-full font-medium transition duration-300">실천하기</a>
            </nav>
        </div>
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t">
            <a href="#about" class="block py-3 px-4 text-gray-600 hover:bg-green-50">단체 소개</a>
            <a href="#animals" class="block py-3 px-4 text-gray-600 hover:bg-green-50">멸종위기 동물</a>
            <a href="#game" class="block py-3 px-4 text-gray-600 hover:bg-green-50">미니 게임</a>
            <a href="#community" class="block py-3 px-4 text-gray-600 hover:bg-green-50">만남의 광장</a>
            <a href="#action" class="block py-3 px-4 text-green-600 font-bold hover:bg-green-50">실천하기</a>
        </div>
    </header>

    <!-- 히어로 섹션 -->
    <section class="relative bg-cover bg-center h-96 sm:h-[500px] flex items-center" 
             style="background-image: url('https://placehold.co/1200x500/004d40/ffffff?text=Welcome+to+Animal+Forest');">
        <div class="absolute inset-0 bg-gray-900 opacity-50"></div>
        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-white z-10 text-center sm:text-left">
            <h1 class="text-4xl sm:text-6xl font-extrabold leading-tight mb-4 drop-shadow-lg">
                우리 모두 함께 <br/><span class="text-yellow-300">모여봐요 동물의 숲</span>
            </h1>
            <p class="text-xl sm:text-2xl font-light mb-8 max-w-2xl drop-shadow-md">
                모든 생명이 어우러져 살아가는 평화로운 숲,<br class="hidden sm:block"> 우리가 함께 지켜나갈 수 있습니다.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center sm:justify-start">
                <a href="#community" class="inline-block bg-green-500 hover:bg-green-600 text-white font-bold py-3 px-8 rounded-full shadow-lg transition duration-300 transform hover:-translate-y-1">
                    응원 메시지 남기기
                </a>
            </div>
        </div>
    </section>

    <!-- 단체 소개 섹션 -->
    <section id="about" class="py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="md:flex md:items-center md:space-x-12">
                <div class="md:w-1/2 mb-8 md:mb-0 relative">
                    <div class="absolute -top-4 -left-4 w-24 h-24 bg-yellow-100 rounded-full z-0"></div>
                    <img src="https://placehold.co/600x400/047857/ffffff?text=Our+Mission" alt="단체 활동 사진" class="relative z-10 rounded-xl shadow-2xl w-full h-auto object-cover transform rotate-2 hover:rotate-0 transition duration-500">
                </div>
                <div class="md:w-1/2">
                    <h2 class="text-3xl sm:text-4xl font-bold mb-4 text-gray-800">
                        <span class="text-green-600">모여봐요 동물의 숲</span>은<br>어떤 곳인가요?
                    </h2>
                    <p class="text-lg text-gray-600 mb-6 leading-relaxed">
                        이름처럼 우리는 모든 동물들이 안전한 숲에 모여 행복하게 살아가는 세상을 꿈꿉니다. 도시의 소음과 위험에서 벗어나, 자연 그대로의 모습으로 공존하는 가치를 전합니다.
                    </p>
                    <ul class="space-y-4 text-gray-700">
                        <li class="flex items-center bg-green-50 p-3 rounded-lg">
                            <span class="text-2xl mr-3">🏡</span> 
                            <span>야생 동물 서식지 복원 및 보호</span>
                        </li>
                        <li class="flex items-center bg-green-50 p-3 rounded-lg">
                            <span class="text-2xl mr-3">🛒</span> 
                            <span>동물 실험 반대 및 윤리적 소비 캠페인</span>
                        </li>
                        <li class="flex items-center bg-green-50 p-3 rounded-lg">
                            <span class="text-2xl mr-3">🎓</span> 
                            <span>미래 세대를 위한 환경 감수성 교육</span>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- 멸종위기 동물 도감 -->
    <section id="animals" class="py-16 sm:py-24 bg-green-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h2 class="text-3xl sm:text-4xl font-bold text-center mb-4 text-green-800">
                우리가 지켜야 할 <span class="text-green-600">멸종위기 동물들</span>
            </h2>
            <p class="text-center text-gray-600 mb-12 max-w-2xl mx-auto">
                이들은 서식지 파괴와 기후 변화로 인해 심각한 위협을 받고 있습니다. 탭을 눌러 각 동물의 이야기를 들어보세요.
            </p>
            <div class="flex flex-col md:flex-row bg-white rounded-2xl shadow-xl overflow-hidden">
                <div class="md:w-1/3 bg-green-100 flex flex-row md:flex-col overflow-x-auto md:overflow-visible">
                    <button onclick="openTab(event, 'tiger')" class="tab-btn active w-full text-left px-6 py-4 font-semibold text-gray-700 hover:bg-green-200 transition duration-300 focus:outline-none border-b md:border-b-0 md:border-l-4 border-transparent flex items-center whitespace-nowrap"><span class="text-2xl mr-3">🐯</span> 시베리아 호랑이</button>
                    <button onclick="openTab(event, 'turtle')" class="tab-btn w-full text-left px-6 py-4 font-semibold text-gray-700 hover:bg-green-200 transition duration-300 focus:outline-none border-b md:border-b-0 md:border-l-4 border-transparent flex items-center whitespace-nowrap"><span class="text-2xl mr-3">🐢</span> 바다거북</button>
                    <button onclick="openTab(event, 'bear')" class="tab-btn w-full text-left px-6 py-4 font-semibold text-gray-700 hover:bg-green-200 transition duration-300 focus:outline-none border-b md:border-b-0 md:border-l-4 border-transparent flex items-center whitespace-nowrap"><span class="text-2xl mr-3">🐻‍❄️</span> 북극곰</button>
                    <button onclick="openTab(event, 'bee')" class="tab-btn w-full text-left px-6 py-4 font-semibold text-gray-700 hover:bg-green-200 transition duration-300 focus:outline-none border-b md:border-b-0 md:border-l-4 border-transparent flex items-center whitespace-nowrap"><span class="text-2xl mr-3">🐝</span> 꿀벌</button>
                </div>
                <div class="md:w-2/3 p-8 min-h-[400px]">
                    <div id="tiger" class="tab-content block animate-fade-in">
                        <div class="flex flex-col md:flex-row gap-6">
                            <img src="https://placehold.co/300x200/orange/white?text=Siberian+Tiger" class="rounded-lg shadow-md w-full md:w-1/2 object-cover" alt="호랑이">
                            <div><h3 class="text-2xl font-bold text-gray-800 mb-2">시베리아 호랑이</h3><span class="inline-block bg-red-100 text-red-600 text-xs px-2 py-1 rounded-full font-bold mb-4">위급 (Critically Endangered)</span><p class="text-gray-600 mb-4">한때 한반도 전역을 누비던 호랑이는 이제 야생에서 찾아보기 힘들어졌습니다.</p></div>
                        </div>
                    </div>
                    <div id="turtle" class="tab-content hidden animate-fade-in">
                        <div class="flex flex-col md:flex-row gap-6">
                            <img src="https://placehold.co/300x200/0ea5e9/white?text=Sea+Turtle" class="rounded-lg shadow-md w-full md:w-1/2 object-cover" alt="바다거북">
                            <div><h3 class="text-2xl font-bold text-gray-800 mb-2">바다거북</h3><span class="inline-block bg-orange-100 text-orange-600 text-xs px-2 py-1 rounded-full font-bold mb-4">위기 (Endangered)</span><p class="text-gray-600 mb-4">해양 오염, 특히 플라스틱 쓰레기를 먹이로 착각하여 섭취하는 문제로 고통받고 있습니다.</p></div>
                        </div>
                    </div>
                    <div id="bear" class="tab-content hidden animate-fade-in">
                        <div class="flex flex-col md:flex-row gap-6">
                            <img src="https://placehold.co/300x200/e2e8f0/333333?text=Polar+Bear" class="rounded-lg shadow-md w-full md:w-1/2 object-cover" alt="북극곰">
                            <div><h3 class="text-2xl font-bold text-gray-800 mb-2">북극곰</h3><span class="inline-block bg-yellow-100 text-yellow-600 text-xs px-2 py-1 rounded-full font-bold mb-4">취약 (Vulnerable)</span><p class="text-gray-600 mb-4">지구 온난화로 인해 북극의 빙하가 녹아내리면서 북극곰들의 사냥터가 사라지고 있습니다.</p></div>
                        </div>
                    </div>
                    <div id="bee" class="tab-content hidden animate-fade-in">
                        <div class="flex flex-col md:flex-row gap-6">
                            <img src="https://placehold.co/300x200/fbbf24/333333?text=Honey+Bee" class="rounded-lg shadow-md w-full md:w-1/2 object-cover" alt="꿀벌">
                            <div><h3 class="text-2xl font-bold text-gray-800 mb-2">꿀벌</h3><span class="inline-block bg-red-100 text-red-600 text-xs px-2 py-1 rounded-full font-bold mb-4">개체수 급감</span><p class="text-gray-600 mb-4">기후 변화와 살충제 사용으로 인해 생태계 유지에 필수적인 꿀벌이 사라지고 있습니다.</p></div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 미니 게임 -->
    <section id="game" class="py-16 sm:py-24 bg-white relative overflow-hidden">
        <div class="absolute top-0 left-0 w-full h-full opacity-10 pointer-events-none" style="background-image: radial-gradient(#059669 2px, transparent 2px); background-size: 30px 30px;"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10">
            <h2 class="text-3xl sm:text-4xl font-bold mb-4 text-gray-800">
                🚨 경각심 미니 게임: <span class="text-red-600">숲 청소하기</span>
            </h2>
            <p class="text-lg text-gray-600 mb-8 max-w-2xl mx-auto">
                숲에 버려진 쓰레기를 시간 내에 제거해주세요! 깨끗한 숲이 동물들을 지킵니다.
            </p>
            <div class="flex flex-col sm:flex-row justify-center items-center space-y-4 sm:space-y-0 sm:space-x-8 mb-8">
                <div class="text-2xl font-semibold p-3 bg-white border border-gray-200 rounded-lg shadow-md w-full sm:w-auto">점수: <span id="score" class="text-red-500">0</span></div>
                <div class="text-2xl font-semibold p-3 bg-white border border-gray-200 rounded-lg shadow-md w-full sm:w-auto">남은 시간: <span id="time" class="text-green-500">30</span>초</div>
                <button id="start-button" onclick="startGame()" class="bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-3 px-8 rounded-full shadow-lg transition duration-300 transform hover:scale-105 w-full sm:w-auto">청소 시작</button>
            </div>
            <div id="game-board"></div>
        </div>
    </section>

    <!-- 만남의 광장 (커뮤니티) -->
    <section id="community" class="py-16 sm:py-24 bg-blue-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <h2 class="text-3xl sm:text-4xl font-bold text-center mb-4 text-gray-800">
                📣 <span class="text-green-600">만남의 광장</span>
            </h2>
            <p class="text-center text-gray-600 mb-8">동물 친구들에게 따뜻한 응원의 한마디를 남겨주세요!</p>
            <div class="bg-white p-6 rounded-xl shadow-lg mb-8 border-l-4 border-green-500">
                <form id="guestbook-form" class="flex flex-col gap-4">
                    <div class="flex flex-col sm:flex-row gap-4">
                        <input type="text" id="nickname" placeholder="닉네임" class="border border-gray-300 rounded-lg px-4 py-2 focus:outline-none focus:ring-2 focus:ring-green-500 w-full sm:w-1/3" maxlength="10" required>
                        <input type="text" id="message" placeholder="메시지를 입력하세요 (최대 50자)" class="border border-gray-300 rounded-lg px-4 py-2 focus:outline-none focus:ring-2 focus:ring-green-500 w-full sm:w-2/3" maxlength="50" required>
                    </div>
                    <button type="submit" id="submit-btn" class="bg-green-600 hover:bg-green-700 text-white font-bold py-3 rounded-lg transition duration-300 disabled:opacity-50 disabled:cursor-not-allowed">메시지 등록하기</button>
                </form>
            </div>
            <div id="message-list" class="space-y-4 max-h-[500px] overflow-y-auto pr-2">
                <div class="text-center text-gray-500 py-4">메시지를 불러오는 중입니다...</div>
            </div>
        </div>
    </section>

    <!-- 실천 방법 -->
    <section id="action" class="bg-green-50 py-16 sm:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h2 class="text-3xl sm:text-4xl font-bold text-center mb-4 text-green-700">
                우리의 인식이 <span class="text-green-900">숲을 지킵니다</span>
            </h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mt-12">
                <div class="bg-white p-8 rounded-xl shadow-lg hover:shadow-2xl transition duration-300 flex flex-col items-center">
                    <div class="w-20 h-20 bg-blue-100 rounded-full flex items-center justify-center mb-6 text-4xl">📢</div>
                    <h3 class="text-xl font-bold mb-3 text-center">올바른 인식 확산</h3>
                    <p class="text-gray-600 mb-6 text-sm text-center flex-grow">친구들에게 공유해주세요.</p>
                    <button onclick="openModal('shareModal')" class="w-full bg-blue-500 hover:bg-blue-600 text-white font-semibold py-2 rounded-lg shadow-sm">캠페인 공유하기</button>
                </div>
                <div class="bg-white p-8 rounded-xl shadow-lg hover:shadow-2xl transition duration-300 flex flex-col items-center">
                    <div class="w-20 h-20 bg-orange-100 rounded-full flex items-center justify-center mb-6 text-4xl">🛒</div>
                    <h3 class="text-xl font-bold mb-3 text-center">윤리적 소비 가이드</h3>
                    <p class="text-gray-600 mb-6 text-sm text-center flex-grow">동물 실험을 하지 않는 제품을 선택하세요.</p>
                    <button onclick="openModal('guideModal')" class="w-full bg-orange-500 hover:bg-orange-600 text-white font-semibold py-2 rounded-lg shadow-sm">가이드 보기</button>
                </div>
                <div class="bg-white p-8 rounded-xl shadow-lg hover:shadow-2xl transition duration-300 flex flex-col items-center">
                    <div class="w-20 h-20 bg-green-100 rounded-full flex items-center justify-center mb-6 text-4xl">♻️</div>
                    <h3 class="text-xl font-bold mb-3 text-center">환경 보호 서약</h3>
                    <p class="text-gray-600 mb-6 text-sm text-center flex-grow">작은 실천을 약속해주세요.</p>
                    <button onclick="openModal('pledgeModal')" class="w-full bg-green-500 hover:bg-green-600 text-white font-semibold py-2 rounded-lg shadow-sm">서약하기</button>
                </div>
            </div>
        </div>
    </section>

    <!-- 푸터 -->
    <footer id="contact" class="bg-gray-800 text-white py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row justify-between items-center border-b border-gray-700 pb-8 mb-8">
                <div class="flex items-center gap-3 mb-6 md:mb-0">
                    <span class="text-3xl">🌳🦊</span>
                    <div>
                        <h4 class="text-xl font-bold text-white">모여봐요 동물의 숲</h4>
                        <span class="text-gray-400 text-sm">Save The Animals</span>
                    </div>
                </div>
                <div class="flex space-x-6">
                    <a href="#" class="text-gray-400 hover:text-green-400">이용약관</a>
                    <a href="#" class="text-gray-400 hover:text-green-400">오시는 길</a>
                </div>
            </div>
            <div class="text-center text-gray-600 text-xs mt-12">
                &copy; 2024 모여봐요 동물의 숲. All rights reserved.
            </div>
        </div>
    </footer>

    <!-- 모달: 공유하기 -->
    <div id="shareModal" class="fixed inset-0 z-50 hidden overflow-y-auto">
        <div class="flex items-center justify-center min-h-screen pt-4 px-4 pb-20 text-center sm:block sm:p-0">
            <div class="fixed inset-0 bg-gray-500 bg-opacity-75 transition-opacity" onclick="closeModal('shareModal')"></div>
            <span class="hidden sm:inline-block sm:align-middle sm:h-screen">&#8203;</span>
            <div class="inline-block align-bottom bg-white rounded-lg text-left overflow-hidden shadow-xl transform transition-all sm:my-8 sm:align-middle sm:max-w-lg sm:w-full">
                <div class="bg-white px-4 pt-5 pb-4 sm:p-6 sm:pb-4">
                    <h3 class="text-xl leading-6 font-bold text-gray-900 mb-4 flex items-center">
                        <span class="bg-blue-100 p-2 rounded-full mr-3 text-2xl">🔗</span> 캠페인 링크 공유하기
                    </h3>
                    <div class="mb-4">
                        <label class="block text-gray-700 text-sm font-bold mb-2">공유 링크</label>
                        <div class="flex">
                            <!-- 현재 페이지의 실제 URL을 가져와서 보여줍니다. -->
                            <input type="text" id="shareLink" placeholder="링크를 불러오는 중..." class="shadow appearance-none border rounded-l w-full py-3 px-3 text-gray-700 leading-tight focus:outline-none focus:ring-2 focus:ring-blue-500 bg-gray-50" readonly>
                            <button onclick="copyLink()" class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-2 px-6 rounded-r focus:outline-none transition duration-300">복사</button>
                        </div>
                        <p id="copyMessage" class="text-green-600 font-semibold text-sm mt-2 hidden">링크가 복사되었습니다!</p>
                    </div>
                </div>
                <div class="bg-gray-50 px-4 py-3 sm:px-6 sm:flex sm:flex-row-reverse">
                    <button type="button" class="w-full inline-flex justify-center rounded-md border border-gray-300 shadow-sm px-4 py-2 bg-white text-base font-medium text-gray-700 hover:bg-gray-50 focus:outline-none sm:w-auto sm:text-sm" onclick="closeModal('shareModal')">닫기</button>
                </div>
            </div>
        </div>
    </div>

    <!-- 모달: 가이드, 서약, 알림, 게임 (기존 유지) -->
    <div id="guideModal" class="fixed inset-0 z-50 hidden overflow-y-auto"><div class="flex items-center justify-center min-h-screen pt-4 px-4 pb-20 text-center sm:block sm:p-0"><div class="fixed inset-0 bg-gray-500 bg-opacity-75 transition-opacity" onclick="closeModal('guideModal')"></div><span class="hidden sm:inline-block sm:align-middle sm:h-screen">&#8203;</span><div class="inline-block align-bottom bg-white rounded-lg text-left overflow-hidden shadow-xl transform transition-all sm:my-8 sm:align-middle sm:max-w-lg sm:w-full"><div class="bg-white px-4 pt-5 pb-4 sm:p-6 sm:pb-4"><h3 class="text-xl font-bold mb-4">📝 착한 소비 체크리스트</h3><ul class="space-y-4"><li class="flex items-start bg-orange-50 p-3 rounded-lg"><span class="text-xl mr-3">🐰</span><div><h4 class="font-bold">리핑 버니 마크 확인</h4></div></li></ul></div><div class="bg-gray-50 px-4 py-3 sm:px-6 sm:flex sm:flex-row-reverse"><button type="button" class="w-full inline-flex justify-center rounded-md border border-transparent shadow-sm px-4 py-2 bg-orange-500 text-base font-medium text-white hover:bg-orange-600 focus:outline-none sm:w-auto sm:text-sm" onclick="closeModal('guideModal')">확인</button></div></div></div></div>
    <div id="pledgeModal" class="fixed inset-0 z-50 hidden overflow-y-auto"><div class="flex items-center justify-center min-h-screen pt-4 px-4 pb-20 text-center sm:block sm:p-0"><div class="fixed inset-0 bg-gray-500 bg-opacity-75 transition-opacity" onclick="closeModal('pledgeModal')"></div><span class="hidden sm:inline-block sm:align-middle sm:h-screen">&#8203;</span><div class="inline-block align-bottom bg-white rounded-lg text-left overflow-hidden shadow-xl transform transition-all sm:my-8 sm:align-middle sm:max-w-lg sm:w-full"><div class="bg-white px-4 pt-5 pb-4 sm:p-6 sm:pb-4"><h3 class="text-xl font-bold mb-2">📜 환경 보호 서약</h3><form id="pledgeForm" class="space-y-3"><label class="flex items-center space-x-3 p-3 hover:bg-gray-50 rounded"><input type="checkbox" class="form-checkbox h-5 w-5 text-green-600 rounded"><span class="text-gray-700">🥤 텀블러 사용하기</span></label><label class="flex items-center space-x-3 p-3 hover:bg-gray-50 rounded"><input type="checkbox" class="form-checkbox h-5 w-5 text-green-600 rounded"><span class="text-gray-700">🛍️ 장바구니 사용하기</span></label></form></div><div class="bg-gray-50 px-4 py-3 sm:px-6 sm:flex sm:flex-row-reverse"><button onclick="submitPledge()" class="w-full inline-flex justify-center rounded-md border border-transparent shadow-sm px-4 py-2 bg-green-600 text-base font-medium text-white hover:bg-green-700 focus:outline-none sm:w-auto sm:text-sm">서약 제출</button><button class="mt-3 w-full inline-flex justify-center rounded-md border border-gray-300 shadow-sm px-4 py-2 bg-white text-base font-medium text-gray-700 hover:bg-gray-50 focus:outline-none sm:mt-0 sm:ml-3 sm:w-auto sm:text-sm" onclick="closeModal('pledgeModal')">취소</button></div></div></div></div>
    <div id="alert-modal" class="fixed inset-0 bg-black bg-opacity-50 hidden items-center justify-center z-50 p-4"><div class="bg-white p-6 rounded-lg shadow-2xl max-w-sm w-full transform transition-all duration-300 scale-95 opacity-0" id="alert-box"><h5 class="text-xl font-bold mb-3 text-green-600" id="alert-title">알림</h5><p id="alert-message" class="text-gray-600 mb-6"></p><button onclick="closeAlert()" class="w-full bg-green-500 hover:bg-green-600 text-white font-semibold py-2 rounded-lg">확인</button></div></div>
    <div id="game-modal" class="fixed inset-0 bg-black bg-opacity-50 hidden items-center justify-center z-50 p-4"><div class="bg-white p-8 rounded-xl shadow-2xl max-w-md w-full transform transition-all duration-300 scale-95 opacity-0" id="game-modal-box"><h5 class="text-2xl font-bold mb-2 text-center text-green-800">게임 종료!</h5><p id="game-result-message" class="text-gray-600 text-lg mb-8 text-center"></p><button onclick="hideGameModal()" class="w-full bg-green-500 hover:bg-green-600 text-white font-bold py-3 rounded-lg">확인</button></div></div>

    <!-- 스크립트: Firebase 및 UI 로직 -->
    <script type="module">
        // Firebase 관련 모듈을 가져옵니다.
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, onAuthStateChanged, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, addDoc, onSnapshot, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Firebase 설정 및 초기화
        const firebaseConfig = JSON.parse(__firebase_config);
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);

        const guestbookForm = document.getElementById('guestbook-form');
        const submitBtn = document.getElementById('submit-btn');
        const messageList = document.getElementById('message-list');
        const COLLECTION_NAME = 'messages';

        // 사용자 인증을 초기화합니다.
        const initAuth = async () => {
             if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                await signInWithCustomToken(auth, __initial_auth_token);
            } else {
                await signInAnonymously(auth);
            }
        };
        initAuth();

        // 인증 상태 변경 감지 및 Firestore 리스너 설정
        onAuthStateChanged(auth, (user) => {
            if (user) {
                // 인증이 완료되면 메시지 등록 버튼을 활성화합니다.
                submitBtn.disabled = false;
                
                // 공개 메시지 컬렉션 경로를 설정합니다.
                const q = collection(db, 'artifacts', appId, 'public', 'data', COLLECTION_NAME);
                
                // Firestore에서 실시간으로 메시지 목록을 불러옵니다.
                onSnapshot(q, (snapshot) => {
                    const messages = [];
                    snapshot.forEach((doc) => messages.push({ id: doc.id, ...doc.data() }));
                    // 최신 메시지를 위로 정렬합니다. (timestamp를 기준으로)
                    messages.sort((a, b) => (b.timestamp?.seconds || 0) - (a.timestamp?.seconds || 0));
                    renderMessages(messages);
                });
            }
        });

        // 메시지 목록을 렌더링하는 함수
        function renderMessages(messages) {
            messageList.innerHTML = '';
            if (messages.length === 0) {
                messageList.innerHTML = '<div class="text-center text-gray-500 py-4">첫 메시지를 남겨주세요!</div>';
                return;
            }
            const avatars = ['🦊', '🐰', '🐼', '🐨', '🐯', '🦁', '🐸', '🐔']; // 랜덤 아바타
            messages.forEach(msg => {
                const el = document.createElement('div');
                el.className = 'flex gap-4 items-start animate-fade-in';
                const avatar = avatars[(msg.nickname || '익명').length % avatars.length];
                el.innerHTML = `
                    <div class="flex-shrink-0 text-3xl bg-gray-100 rounded-full w-12 h-12 flex items-center justify-center">${avatar}</div>
                    <div>
                        <div class="flex items-end gap-2 mb-1"><span class="font-bold text-gray-800">${escapeHtml(msg.nickname)}</span></div>
                        <div class="bubble p-3 text-sm text-gray-700 shadow-sm border border-gray-100">${escapeHtml(msg.text)}</div>
                    </div>`;
                messageList.appendChild(el);
            });
        }

        // HTML 엔티티를 이스케이프하여 XSS 공격을 방지합니다.
        function escapeHtml(text) { return text ? text.replace(/&/g, "&amp;").replace(/</g, "&lt;") : ''; }

        // 메시지 제출 이벤트 핸들러
        guestbookForm.addEventListener('submit', async (e) => {
            e.preventDefault();
            if (!auth.currentUser) return; // 인증되지 않은 경우 무시
            const nickname = document.getElementById('nickname').value.trim();
            const message = document.getElementById('message').value.trim();
            if (!nickname || !message) return;

            submitBtn.disabled = true;
            submitBtn.textContent = '등록 중...';
            try {
                // 메시지를 Firestore에 추가합니다.
                await addDoc(collection(db, 'artifacts', appId, 'public', 'data', COLLECTION_NAME), {
                    nickname, text: message, timestamp: serverTimestamp(), uid: auth.currentUser.uid
                });
                document.getElementById('message').value = '';
                document.getElementById('nickname').value = nickname; // 닉네임은 유지
            } catch (error) { 
                console.error("메시지 등록 오류:", error); 
            } 
            finally { 
                submitBtn.disabled = false; 
                submitBtn.textContent = '메시지 등록하기'; 
            }
        });
    </script>
    <script>
        // UI Helpers (모달, 탭, 게임 로직)
        function openModal(id){
            document.getElementById(id).classList.remove('hidden');
            if (id === 'shareModal') {
                // 공유 모달이 열릴 때 현재 페이지의 실제 URL을 가져옵니다.
                document.getElementById('shareLink').value = window.location.href;
            }
        }
        function closeModal(id){document.getElementById(id).classList.add('hidden');if(id==='pledgeModal')document.getElementById('pledgeForm').reset();}
        
        // 링크 복사 기능 (iframe 환경을 위한 document.execCommand('copy') 사용)
        function copyLink(){
            var c=document.getElementById("shareLink");
            c.select();
            document.execCommand("copy");
            document.getElementById("copyMessage").classList.remove('hidden');
            setTimeout(()=>document.getElementById("copyMessage").classList.add('hidden'),3000);
        }
        function submitPledge(){closeModal('pledgeModal');showAlert('서약 완료!', '감사합니다! 지구를 위한 약속을 지켜주세요.');}
        
        // 사용자 정의 알림 모달 표시
        function showAlert(t,m){
            document.getElementById('alert-title').innerText=t;
            document.getElementById('alert-message').innerText=m;
            document.getElementById('alert-modal').classList.remove('hidden');
            document.getElementById('alert-modal').classList.add('flex');
            setTimeout(() => {
                document.getElementById('alert-box').classList.remove('scale-95', 'opacity-0');
                document.getElementById('alert-box').classList.add('scale-100', 'opacity-100');
            }, 10);
        }
        function closeAlert(){
            document.getElementById('alert-box').classList.remove('scale-100', 'opacity-100');
            document.getElementById('alert-box').classList.add('scale-95', 'opacity-0');
            setTimeout(() => {
                document.getElementById('alert-modal').classList.add('hidden');
                document.getElementById('alert-modal').classList.remove('flex');
            }, 300);
        }
        
        // 동물 정보 탭 전환
        function openTab(e,n){
            const tc=document.getElementsByClassName("tab-content");for(let i=0;i<tc.length;i++){tc[i].classList.add("hidden");tc[i].classList.remove("block");}
            const tb=document.getElementsByClassName("tab-btn");for(let i=0;i<tb.length;i++)tb[i].classList.remove("active","bg-green-600","text-white");
            document.getElementById(n).classList.remove("hidden");document.getElementById(n).classList.add("block");e.currentTarget.classList.add("active","bg-green-600","text-white");
        }
        
        // 페이지 로드 시 첫 번째 탭 활성화
        document.addEventListener('DOMContentLoaded', () => {
            const firstTabBtn = document.querySelector('.tab-btn');
            if (firstTabBtn) {
                firstTabBtn.classList.add("active", "bg-green-600", "text-white");
                document.getElementById('tiger').classList.remove("hidden");
                document.getElementById('tiger').classList.add("block");
            }
        });


        // 미니 게임 로직
        let score=0, timeLeft=30, gameInterval, isGameRunning=false;
        function startGame(){
            if(isGameRunning)return; isGameRunning=true; score=0; timeLeft=30;
            document.getElementById('score').innerText=0; document.getElementById('time').innerText=30;
            const b=document.getElementById('game-board'); b.innerHTML='';
            // 25개 셀 생성 및 초기화
            for(let i=0;i<25;i++){
                let d=document.createElement('div');d.className='game-cell';
                // 쓰레기(🗑️)를 클릭하면 점수 증가 및 셀 초기화
                d.onclick=function(){if(isGameRunning&&this.innerHTML.includes('🗑️')){score++;this.innerHTML='✨';document.getElementById('score').innerText=score;}};
                b.appendChild(d);
            }
            // 게임 루프 (1초마다 실행)
            gameInterval=setInterval(()=>{
                timeLeft--;document.getElementById('time').innerText=timeLeft;
                
                // 1초마다 쓰레기 랜덤 생성
                if(timeLeft%1===0&&timeLeft>0){
                    const cells=document.getElementsByClassName('game-cell');
                    // 현재 비어있는 셀만 찾습니다.
                    const emptyCells = Array.from(cells).filter(cell => cell.innerHTML === '');
                    if (emptyCells.length > 0) {
                        const randomIndex = Math.floor(Math.random() * emptyCells.length);
                        // 쓰레기 이모지 삽입
                        emptyCells[randomIndex].innerHTML = '🗑️';
                    }
                }
                
                // 시간 종료
                if(timeLeft<=0){
                    clearInterval(gameInterval);isGameRunning=false;
                    // 게임 종료 모달 표시
                    document.getElementById('game-modal').classList.remove('hidden');
                    document.getElementById('game-modal').classList.add('flex');
                     setTimeout(() => {
                        document.getElementById('game-modal-box').classList.remove('scale-95', 'opacity-0');
                        document.getElementById('game-modal-box').classList.add('scale-100', 'opacity-100');
                    }, 10);
                    document.getElementById('game-result-message').innerText=`최종 점수: ${score}점! 숲을 깨끗하게 지켜주셔서 감사합니다.`;
                }
            },1000);
        }
        
        // 게임 종료 모달 숨기기
        function hideGameModal(){
            document.getElementById('game-modal-box').classList.remove('scale-100', 'opacity-100');
            document.getElementById('game-modal-box').classList.add('scale-95', 'opacity-0');
            setTimeout(() => {
                document.getElementById('game-modal').classList.add('hidden');
                document.getElementById('game-modal').classList.remove('flex');
            }, 300);
        }
        
        // 페이지 로드 시 게임 보드 초기화
        window.onload=function(){
            const b=document.getElementById('game-board');
            if(b&&b.children.length===0)for(let i=0;i<25;i++){let d=document.createElement('div');d.className='game-cell';b.appendChild(d);}
        };
    </script>
</body>
</html>
