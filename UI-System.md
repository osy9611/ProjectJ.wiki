# UI System

<aside>

Project J에서는 UI의 전체적인 관리를 위해 UI System을 구현했다.
해당 시스템은 UIManager를 중심으로 Scene UI, Popup UI, Element UI를 체계적으로 관리하였다.

</aside>

### UI System 의 전체 구조

<img src="https://github.com/user-attachments/assets/e4d170e9-0ea2-4df5-92cb-78acafa654bf" width="55%" height="55%">


### 주요 클래스 설명

- UI 계층 구조
    - Scene UI : 현재 씬에서 HUD 및 UI 관리
    - Popup UI : Stack 기반으로 관리하며, 여러 개의 팝업을 동시에 처리 가능
    - Element UI : UI 내의 버튼, 텍스트 등의 UI 요소 관리
    - UI 계층 구조 코드 예시
        
        ```csharp
        public class UI_Scene : UI_Base
        {
            [SerializeField] UI_Popup[] popupInfos;
            public UI_Popup[] PopupInfo { get => popupInfos; set => popupInfos = value; }
        
            [SerializeField] UI_Element[] elemInfos;
            public UI_Element[] ElemInfos { get => elemInfos; set => elemInfos = value; }
        
            public override void Init()
            {
                foreach (var popup in popupInfos)
                    popup.gameObject.SetActive(false);
            }
        }
        ```
        
    - Popup UI 관리 코드
        
        ```csharp
        public class UI_Popup : UI_Base
        {
            public System.Action<UI_Popup> OnShowPopupUIHandler;
            public System.Action<UI_Popup> OnClosePopupUIHandler;
        
            public virtual void ShowPopupUI()
            {
                OnShowPopupUIHandler?.Invoke(this);
            }
        
            public virtual void ClosePopupUI()
            {
                OnClosePopupUIHandler?.Invoke(this);
            }
        }
        
        ```
        
- UI Manager를 통한 UI 관리
    - UIManager를 활용하여 UI를 동적으로 로드 및 관리
    - UI_Popup을 Stack 구조로 관리하여 추적 및 이전 UI_Popup 복구 기능 구현
    - 주요 코드
        
        ```csharp
        private Stack<UI_Popup> popupStack = new Stack<UI_Popup>();
        
        public void ShowPopupUI<T>(string name = null) where T : UI_Popup
        {
            if (popupInfos.TryGetValue(name, out var popup))
            {
                popup.gameObject.SetActive(true);
                popupStack.Push(popup);
            }
        }
        
        public void ClosePopupUI()
        {
            if (popupStack.Count == 0)
                return;
            
            UI_Popup popup = popupStack.Pop();
            popup.gameObject.SetActive(false);
            orderLayer--;
        }
        
        ```
    
- UI 이벤트 처리 시스템
    - UI_EventHandler를 활용하여 입력 이벤트를 통합 관리
    - OnClick, OnDrag, OnPointerDown 등 다양한 이벤트 핸들링 지원
    - UI 이벤트 처리 코드
        
        ```csharp
        public class UI_EventHandler : OnScreenControl, IPointerClickHandler, IDragHandler
        {
            public System.Action<PointerEventData> OnPointerDownHandler;
            public System.Action<PointerEventData> OnDragHandler;
            public System.Action<PointerEventData> OnPointerUpHandler;
            public System.Action<PointerEventData> OnClickHandler;
        
            public void OnPointerClick(PointerEventData eventData)
            {
                OnClickHandler?.Invoke(eventData);
            }
        }
        
        ```
        
    - UI 이벤트 바인딩 코드
        
        ```csharp
        public static void BindEvent(GameObject go, Action<PointerEventData> action, Define.UIEvent type)
        {
            UI_EventHandler handle = go.GetComponent<UI_EventHandler>() ?? go.AddComponent<UI_EventHandler>();
        
            switch (type)
            {
                case Define.UIEvent.Click:
                    handle.OnClickHandler += action;
                    break;
                case Define.UIEvent.Drag:
                    handle.OnDragHandler += action;
                    break;
            }
        }
        
        ```