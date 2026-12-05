---
title: JAWS 키와 가상 커서 (JAWS Keyboard Commands and Virtual Cursor)
aka: []
category: ui-ux
level: beginner
summary: JAWS의 다양한 커서 모드와 키보드 동작 방식, 그리고 폼 모드 전환에 관한 기술적 특성을 다룹니다.
tags:
  - jaws
  - accessibility
  - screen-reader
related: []
sources:
  - https://dequeuniversity.com/screenreaders/jaws-keyboard-shortcuts
  - https://support.freedomscientific.com/content/documents/manuals/jaws/keystrokes.txt
  - https://www.accessible-data-interfaces.com/testing-accessibility-for-data-uis/assistive-technology-behaviour-differences/jaws-virtual-cursor-versus-forms-mode-in-data-grids/
updatedAt: 2026-12-06
---

> ⚠ 로컬 모델(gemma4:26b-a4b-64k) 자동 초안 — 2026-12-06 주간 조사. 사이트에 공개되지 않았다. 공개 전 Claude Code `review-drafts` 로 원문 대조·보강이 필요하다.
> 주제(backlog): JAWS 키와 가상 커서 (JAWS Keyboard Commands and Virtual Cursor)

## 커서의 종류와 기능

PC Cursor는 화면상의 일반적인 커서로, 활성화 시 커서를 배치할 수 있는 곳으로 이동할 수 있다. (근거 8)

Virtual PC Cursor는 PC Cursor와 유사하며 HTML 문서를 탐색하는 데 사용된다. (근거 9)

JAWS Cursor는 화면상의 마우스 포인터로, 활성화 시 일반적인 커서가 갈 수 없는 영역도 탐색할 수 있다. (근거 10)

## 커서 호출 및 라우팅

JAWS Cursor는 NUM PAD MINUS 또는 CAPS LOCK+P를 사용하여 호출할 수 있다. (근거 16)

PC Cursor는 NUM PAD PLUS 또는 CAPS LOCK+SEMICOLON을 사용하여 호출할 수 있다. (근거 17)

Touch Cursor는 SHIFT+NUM PAD PLUS 또는 CAPS LOCK+SHIFT+SEMICOLON을 사용하여 호출할 수 있다. (근거 18)

JAWS Cursor를 PC Cursor로 라우팅하려면 INSERT+NUM PAD MINUS 또는 CAPS LOCK+LEFT BRACKET을 사용한다. (근거 19)

PC Cursor를 JAWS Cursor로 라우팅하려면 INSERT+NUM PAD PLUS 또는 CAPS LOCK+APOSTROPHE를 사용한다. (근거 20)

## 탐색 모드와 폼 모드

Browse Mode(탐색 모드)에서는 헤딩, 랜드마크, 링크 등을 사용하여 페이지를 탐색할 수 있다. (근거 15)

JAWS의 가상 커서 모드에서 화살표 키는 페이지에 도달하는 대신 JAWS 자체의 버퍼 내에서 커서를 이동시킨다. (근거 1)

Tab, 화살표 키 또는 JAWS Cursor를 사용하여 폼(Form)에 진입하면 JAWS는 자동으로 Browse Mode를 종료하고 Forms Mode(양식 모드)로 전환된다. (근거 11)

양식 필드에 포커스가 있을 때 Enter를 누르면 Forms Mode를 활성화할 수 있다. (근거 13)

Forms Mode에서는 사용자가 텍스트를 입력할 수 있도록 일부 키 입력 방식이 변경된다. (근거 12)

사용자는 Escape 키나 플러스(+) 키를 사용하여 언제든지 Forms Mode에서 벗어날 수 있어야 한다. (근거 7)

숫자 키패드의 Plus(+) 키를 누르면 다시 Browse Mode로 돌아가 일반적인 탐색 키를 사용할 수 있다. (근거 14)

## 복합 위젯과 역할(Role)

JAWS는 폼 컨트롤이나 그리드(grid), 트리그리드(treegrid)와 같은 복합 위젯 역할을 가진 요소에 포커스가 들어가면 자동으로 Forms Mode로 전환된다. (근거 2)

복합 역할을 부여하면 사용자의 읽기 명령을 가져가는 대신 위젯이 자체적으로 키보드를 처리해야 한다는 약속이 수반된다. (근거 3)

복합 역할을 사용할 경우, 사용자가 화살표 키를 포함한 모든 내비게이션 키를 사용할 수 있도록 구현해야 한다. (근거 6)

정렬, 필터링, 링크 이동이 주된 상호작용인 테이블에는 복합 역할을 사용하지 않는 것이 좋다. (근거 4)

데이터 뷰에 role="application"을 사용하면 하위 트리 전체의 Browse Mode가 억제되어 사용자가 내용을 읽을 수 없게 된다. (근거 5)

## 기타 커서 제어

JAWS Cursor의 위치를 제한하려면 INSERT+R 또는 CAPS LOCK+R을 사용한다. (근거 21)

현재 컨트롤을 가상화하려면 INSERT+SHIFT+V 또는 CAPS LOCK+SHIFT+V를 사용한다. (근거 22)

창을 가상화하려면 ALT+INSERT+W 또는 ALT+CAPS LOCK+W를 사용한다. (근거 23)

## 검토용 근거 (공개 전 삭제)

1. JAWS의 가상 커서 모드에서 화살표 키는 페이지에 도달하는 대신 JAWS 자체의 버퍼 내에서 커서를 이동시킨다.
   - "JAWS reads pages through a virtual buffer and, in that mode, arrow keys move its own cursor rather than reaching the page." — https://www.accessible-data-interfaces.com/testing-accessibility-for-data-uis/assistive-technology-behaviour-differences/jaws-virtual-cursor-versus-forms-mode-in-data-grids/
2. JAWS는 폼 컨트롤이나 그리드, 트리그리드와 같은 복합 위젯 역할을 가진 요소에 포커스가 들어가면 자동으로 폼 모드로 전환된다.
   - "JAWS switches into forms mode — sometimes called application mode — automatically when focus enters a form control or an element whose role implies a composite widget: grid , treegrid , listbox , menu , tree , tablist , application ." — https://www.accessible-data-interfaces.com/testing-accessibility-for-data-uis/assistive-technology-behaviour-differences/jaws-virtual-cursor-versus-forms-mode-in-data-grids/
3. 복합 역할을 부여하면 사용자의 읽기 명령을 가져가는 대신 위젯이 자체적으로 키보드를 처리해야 한다는 약속이 수반된다.
   - "By taking one of those roles you are telling the reader that your widget handles its own keyboard, and the reader stops offering its own navigation in exchange." — https://www.accessible-data-interfaces.com/testing-accessibility-for-data-uis/assistive-technology-behaviour-differences/jaws-virtual-cursor-versus-forms-mode-in-data-grids/
4. 정렬, 필터링, 링크 이동이 주된 상호작용인 테이블에는 복합 역할을 사용하지 않는 것이 좋다.
   - "Do not take one for a table whose interactions are sorting, filtering and following links. Those work perfectly in virtual cursor mode, and the reader’s own table navigation commands — which let a user move down a column comparing values — are worth more than arrow-key handlers." — https://www.accessible-data-interfaces.com/testing-accessibility-for-data-uis/assistive-technology-behaviour-differences/jaws-virtual-cursor-versus-forms-mode-in-data-grids/
5. 데이터 뷰에 role="application"을 사용하면 하위 트리 전체의 브라우즈 모드가 억제되어 사용자가 내용을 읽을 수 없게 된다.
   - "Do not use role="application" on a data view. It suppresses browse mode across the whole subtree, including any prose inside it, and users cannot read the content at all without leaving the region." — https://www.accessible-data-interfaces.com/testing-accessibility-for-data-uis/assistive-technology-behaviour-differences/jaws-virtual-cursor-versus-forms-mode-in-data-grids/
6. 복합 역할을 사용할 경우, 사용자가 화살표 키를 포함한 모든 내비게이션 키를 사용할 수 있도록 구현해야 한다.
   - "If you take role="grid" and do not implement arrow keys, Home, End and the Ctrl combinations, the user is left with a widget that has taken their reading commands away and given nothing back." — https://www.accessible-data-interfaces.com/testing-accessibility-for-data-uis/assistive-technology-behaviour-differences/jaws-virtual-cursor-versus-forms-mode-in-data-grids/
7. 사용자는 Escape 키나 플러스(+) 키를 사용하여 언제든지 폼 모드에서 벗어날 수 있어야 한다.
   - "The user can leave it at any time with the Escape or the plus key, so the widget must still be usable when they do" — https://www.accessible-data-interfaces.com/testing-accessibility-for-data-uis/assistive-technology-behaviour-differences/jaws-virtual-cursor-versus-forms-mode-in-data-grids/
8. PC 커서는 화면상의 일반적인 커서로, 활성화 시 커서를 배치할 수 있는 곳으로 이동할 수 있습니다.
   - "PC Cursor: The usual cursor on the screen. When activated, users can move this cursor around the screen. It can only go where a cursor can be placed." — https://dequeuniversity.com/screenreaders/jaws-keyboard-shortcuts
9. 가상 PC 커서는 PC 커서와 유사하며 HTML 문서를 탐색하는 데 사용됩니다.
   - "Virtual PC Cursor: The virtual PC cursor is similar to the PC Cursor, and is used for navigating HTML documents." — https://dequeuniversity.com/screenreaders/jaws-keyboard-shortcuts
10. JAWS 커서는 화면상의 마우스 포인터로, 활성화 시 일반적인 커서가 갈 수 없는 영역도 탐색할 수 있습니다.
   - "JAWS cursor: is the mouse pointer on the screen. When activated, users can move around the screen and navigate through areas where a normal cursor cannot go." — https://dequeuniversity.com/screenreaders/jaws-keyboard-shortcuts
11. Tab, 화살표 키 또는 JAWS 커서를 사용하여 양식(Form)에 진입하면 JAWS는 자동으로 탐색 모드(Browse Mode)를 종료하고 양식 모드(Forms Mode)로 전환됩니다.
   - "When entering a form using Tab , Arrow Keys , or the JAWS cursor, JAWS automatically leaves Browse Mode and enters Forms Mode." — https://dequeuniversity.com/screenreaders/jaws-keyboard-shortcuts
12. 양식 모드에서는 사용자가 텍스트를 입력할 수 있도록 일부 키 입력 방식이 변경됩니다.
   - "This changes some of the keystrokes so that the user can enter text." — https://dequeuniversity.com/screenreaders/jaws-keyboard-shortcuts
13. 양식 필드에 포커스가 있을 때 Enter를 누르면 양식 모드를 활성화할 수 있습니다.
   - "If Forms mode does not activate automatically, press Enter when on a form field to activate it." — https://dequeuniversity.com/screenreaders/jaws-keyboard-shortcuts
14. 숫자 키패드의 Plus(+) 키를 누르면 다시 탐색 모드로 돌아가 일반적인 탐색 키를 사용할 수 있습니다.
   - "Press the Numpad Plus ( + ) to go back to browse mode and use normal navigation keystrokes." — https://dequeuniversity.com/screenreaders/jaws-keyboard-shortcuts
15. 탐색 모드(Browse Mode)를 사용하면 헤딩, 랜드마크, 링크 등을 사용하여 페이지를 탐색할 수 있습니다.
   - "Browse mode allows you to navigate the page using standard screen reader shortcuts (e.g. to navigate headings, landmarks, links, etc.)" — https://dequeuniversity.com/screenreaders/jaws-keyboard-shortcuts
16. JAWS 커서는 NUM PAD MINUS 또는 CAPS LOCK+P를 사용하여 호출할 수 있습니다.
   - "JAWS Cursor NUM PAD MINUS CAPS LOCK+P" — https://support.freedomscientific.com/content/documents/manuals/jaws/keystrokes.txt
17. PC 커서는 NUM PAD PLUS 또는 CAPS LOCK+SEMICOLON을 사용하여 호출할 수 있습니다.
   - "PC Cursor NUM PAD PLUS CAPS LOCK+SEMICOLON" — https://support.freedomscientific.com/content/documents/manuals/jaws/keystrokes.txt
18. 터치 커서는 SHIFT+NUM PAD PLUS 또는 CAPS LOCK+SHIFT+SEMICOLON을 사용하여 호출할 수 있습니다.
   - "Touch Cursor SHIFT+NUM PAD PLUS CAPS LOCK+SHIFT+SEMICOLON" — https://support.freedomscientific.com/content/documents/manuals/jaws/keystrokes.txt
19. JAWS 커서를 PC 커서로 라우팅하려면 INSERT+NUM PAD MINUS 또는 CAPS LOCK+LEFT BRACKET을 사용합니다.
   - "Route JAWS Cursor to PC Cursor INSERT+NUM PAD MINUS CAPS LOCK+LEFT BRACKET" — https://support.freedomscientific.com/content/documents/manuals/jaws/keystrokes.txt
20. PC 커서를 JAWS 커서로 라우팅하려면 INSERT+NUM PAD PLUS 또는 CAPS LOCK+APOSTROPHE를 사용합니다.
   - "Route PC Cursor to JAWS Cursor INSERT+NUM PAD PLUS CAPS LOCK+APOSTROPHE" — https://support.freedomscientific.com/content/documents/manuals/jaws/keystrokes.txt
21. JAWS 커서의 위치를 제한하려면 INSERT+R 또는 CAPS LOCK+R을 사용합니다.
   - "Restrict JAWS Cursor INSERT+R CAPS LOCK+R" — https://support.freedomscientific.com/content/documents/manuals/jaws/keystrokes.txt
22. 현재 컨트롤을 가상화하려면 INSERT+SHIFT+V 또는 CAPS LOCK+SHIFT+V를 사용합니다.
   - "Virtualize Current Control INSERT+SHIFT+V CAPS LOCK+SHIFT+V" — https://support.freedomscientific.com/content/documents/manuals/jaws/keystrokes.txt
23. 창을 가상화하려면 ALT+INSERT+W 또는 ALT+CAPS LOCK+W를 사용합니다.
   - "Virtualize Window ALT+INSERT+W ALT+CAPS LOCK+W" — https://support.freedomscientific.com/content/documents/manuals/jaws/keystrokes.txt
