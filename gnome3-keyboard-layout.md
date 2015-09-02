~~~bash
gsettings set org.gnome.settings-daemon.plugins.keyboard active false
~~~

~~~javascript

/usr/share/gnome-shell/js/ui/status/keyboard.js:433 function InputSourceIndicator._modifiersSwitcher()

+ window.log("here I'm");

Alt+F2, R

tail -f ~/.cache/upstart/gnome-session-GNOME.log

Press Alt_R (or what you've assigned to switch modifier key)

Gjs-Message: JS LOG: here I'm

~~~


~~~javascript
this._inputSources = {
	"0": {
		"__caller__": null,
		"type": "xkb",
		"id": "us",
		"displayName": "Английская (США)",
		"_shortName": "en",
		"index": 0,
		"_menuItem": {
			"__caller__": null,
			"actor": {
				"label_actor": {}
			},
			"_ornament": 1,
			"_ornamentLabel": {
				"text": "•"
			},
			"_parent": {
				"__caller__": null,
				"sourceActor": {
					"_delegate": {
						"container": {},
						"_natHPadding": 12,
						"_minHPadding": 6,
						"_container": {},
						"_hbox": {},
						"_ibusSources": {},
						"_mruSources": [
							null,
							{
								"__caller__": null,
								"type": "xkb",
								"id": "ru",
								"displayName": "Русская",
								"_shortName": "ru",
								"index": 1,
								"_menuItem": {
									"__caller__": null,
									"actor": {
										"label_actor": {}
									},
									"_ornament": 0,
									"_ornamentLabel": {
										"text": ""
									},
									"active": false,
									"_activatable": true,
									"_sensitive": true,
									"indicator": {},
									"_signalConnections": [
										{
											"id": 1,
											"name": "activate",
											"disconnected": false
										},
										{
											"id": 2,
											"name": "active-changed",
											"disconnected": false
										},
										{
											"id": 3,
											"name": "sensitive-changed",
											"disconnected": false
										},
										{
											"id": 4,
											"name": "activate",
											"disconnected": false
										},
										{
											"id": 5,
											"name": "destroy",
											"disconnected": false
										}
									],
									"_nextConnectionId": 6,
									"_activeChangeId": 2,
									"_sensitiveChangeId": 3,
									"_activateId": 4,
									"_parentSensitiveChangeId": 15,
									"_popupMenuDestroyId": 5
								},
								"_indicatorLabel": {},
								"properties": null,
								"_signalConnections": [
									{
										"id": 1,
										"name": "activate",
										"disconnected": false
									}
								],
								"_nextConnectionId": 2
							}
						],
						"_keybindingAction": 86,
						"_keybindingActionBackward": 87,
						"_settings": {},
						"_xkbInfo": {},
						"_propSeparator": {
							"__caller__": null,
							"actor": {
								"label_actor": {}
							},
							"_ornament": 0,
							"_ornamentLabel": {},
							"active": false,
							"_activatable": false,
							"_sensitive": true,
							"_separator": {
								"__caller__": null,
								"actor": {}
							},
							"_signalConnections": [
								{
									"id": 1,
									"name": "active-changed",
									"disconnected": false
								},
								{
									"id": 2,
									"name": "sensitive-changed",
									"disconnected": false
								},
								{
									"id": 3,
									"name": "activate",
									"disconnected": false
								},
								{
									"id": 4,
									"name": "destroy",
									"disconnected": false
								},
								{
									"id": 5,
									"name": "destroy",
									"disconnected": false
								}
							],
							"_nextConnectionId": 6,
							"_activeChangeId": 1,
							"_sensitiveChangeId": 2,
							"_activateId": 3,
							"_parentSensitiveChangeId": 2,
							"_popupMenuDestroyId": 4
						},
						"_propSection": {
							"__caller__": null,
							"box": {},
							"length": 0,
							"isOpen": true,
							"blockSourceEvents": false,
							"_activeMenuItem": null,
							"_settingsActions": {},
							"_sensitive": true,
							"_sessionUpdatedId": 10,
							"_signalConnections": [
								{
									"id": 1,
									"name": "active-changed",
									"disconnected": false
								},
								{
									"id": 2,
									"name": "destroy",
									"disconnected": false
								}
							],
							"_nextConnectionId": 3
						},
						"_ibusReady": true,
						"_ibusManager": {
							"__caller__": null,
							"_candidatePopup": {
								"__caller__": null,
								"_cursor": {},
								"_boxPointer": {
									"__caller__": null,
									"_arrowSide": 0,
									"_userArrowSide": 0,
									"_arrowOrigin": 0,
									"_arrowActor": null,
									"actor": {
										"visible": false,
										"style_class": "candidate-popup-boxpointer",
										"opacity": 0
									},
									"_container": {},
									"bin": {},
									"_border": {},
									"_xOffset": 0,
									"_yOffset": 0,
									"_xPosition": 0,
									"_yPosition": 0,
									"_sourceAlignment": 0.5,
									"_capturedEventId": 2909,
									"__ShellTweenerState": {}
								},
								"_preeditText": {},
								"_auxText": {
									"visible": false,
									"text": ""
								},
								"_candidateArea": {
									"__caller__": null,
									"actor": {
										"visible": false,
										"vertical": true
									},
									"_candidateBoxes": [
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										},
										{
											"_indexLabel": {},
											"_candidateLabel": {},
											"visible": false
										}
									],
									"_buttonBox": {},
									"_previousButton": {
										"child": {
											"icon_name": "go-up-symbolic"
										}
									},
									"_nextButton": {
										"child": {
											"icon_name": "go-down-symbolic"
										}
									},
									"_orientation": 2,
									"_cursorPosition": 0,
									"_signalConnections": [
										{
											"id": 1,
											"name": "previous-page",
											"disconnected": false
										},
										{
											"id": 2,
											"name": "next-page",
											"disconnected": false
										},
										{
											"id": 3,
											"name": "candidate-clicked",
											"disconnected": false
										}
									],
									"_nextConnectionId": 4
								},
								"_panelService": {}
							},
							"_engines": {
								"xkb:ru:phonetic:rus": {},
								"xkb:gb:dvorak:eng": {},
								"xkb:ru::rus": {},
								"xkb:ro::rum": {},
								"xkb:ua::ukr": {},
								"xkb:hr::scr": {},
								"xkb:kr:kr104:kor": {},
								"xkb:de:neo:ger": {},
								"xkb:ca:eng:eng": {},
								"xkb:de::ger": {},
								"xkb:gb:extd:eng": {},
								"xkb:se:dvorak:swe": {},
								"xkb:ee::est": {},
								"xkb:sk::slo": {},
								"xkb:se::swe": {},
								"xkb:cz::cze": {},
								"xkb:jp::jpn": {},
								"xkb:ch:fr:fra": {},
								"xkb:latam::spa": {},
								"xkb:be::ger": {},
								"xkb:hu::hun": {},
								"xkb:il::heb": {},
								"xkb:bg::bul": {},
								"xkb:rs::srp": {},
								"xkb:be::fra": {},
								"xkb:us:dvorak:eng": {},
								"xkb:de:dvorak:ger": {},
								"xkb:gr::gre": {},
								"xkb:fi::fin": {},
								"xkb:fr::fra": {},
								"xkb:ara::ara": {},
								"xkb:us::eng": {},
								"xkb:no::nor": {},
								"xkb:pl:dvorak:pol": {},
								"xkb:br::por": {},
								"xkb:pl::pol": {},
								"xkb:tr::tur": {},
								"xkb:no:dvorak:nor": {},
								"xkb:ca::fra": {},
								"xkb:es:cat:cat": {},
								"xkb:us:intl:eng": {},
								"xkb:es::spa": {},
								"xkb:us:altgr-intl:eng": {},
								"xkb:us:colemak:eng": {},
								"xkb:si::slv": {},
								"xkb:ch::ger": {},
								"xkb:lv:apostrophe:lav": {},
								"xkb:be::nld": {},
								"pinyin": {},
								"xkb:pt::por": {},
								"bopomofo": {},
								"xkb:fr:dvorak:fra": {},
								"xkb:lt::lit": {},
								"xkb:bg:phonetic:bul": {},
								"xkb:br:dvorak:por": {},
								"xkb:sk:qwerty:slo": {},
								"xkb:fr:bepo:fra": {},
								"xkb:it::ita": {},
								"xkb:dk::dan": {},
								"xkb:fr:oss:fra": {}
							},
							"_ready": true,
							"_registerPropertiesId": 8250,
							"_currentEngineName": "xkb:us::eng",
							"_ibus": {},
							"_signalConnections": [
								{
									"id": 1,
									"name": "properties-registered",
									"disconnected": false
								},
								{
									"id": 2,
									"name": "property-updated",
									"disconnected": false
								}
							],
							"_nextConnectionId": 3
						},
						"_keyboardManager": {
							"g_default_timeout": 4000
						},
						"_showLayoutItem": {
							"__caller__": null,
							"actor": {
								"label_actor": {},
								"visible": true
							},
							"_ornament": 0,
							"_ornamentLabel": {},
							"active": false,
							"_activatable": true,
							"_sensitive": true,
							"_signalConnections": [
								{
									"id": 1,
									"name": "active-changed",
									"disconnected": false
								},
								{
									"id": 2,
									"name": "sensitive-changed",
									"disconnected": false
								},
								{
									"id": 3,
									"name": "activate",
									"disconnected": false
								},
								{
									"id": 4,
									"name": "destroy",
									"disconnected": false
								},
								{
									"id": 5,
									"name": "activate",
									"disconnected": false
								}
							],
							"_nextConnectionId": 6,
							"_activeChangeId": 1,
							"_sensitiveChangeId": 2,
							"_activateId": 3,
							"_parentSensitiveChangeId": 11,
							"_popupMenuDestroyId": 4
						},
						"_sourcesPerWindow": true,
						"_focusWindowNotifyId": 3632,
						"_overviewShowingId": 9,
						"_overviewHiddenId": 10,
						"_signalConnections": [
							{
								"id": 1,
								"name": "destroy",
								"disconnected": false
							}
						],
						"_nextConnectionId": 2
					},
					"__grabHelperDestroyId": 3633
				},
				"_parent": null,
				"box": {},
				"length": 8,
				"isOpen": false,
				"blockSourceEvents": false,
				"_activeMenuItem": null,
				"_settingsActions": {},
				"_sensitive": true,
				"_sessionUpdatedId": 9,
				"_arrowAlignment": 0,
				"_arrowSide": 0,
				"_boxPointer": {
					"__caller__": null,
					"_arrowSide": 0,
					"_userArrowSide": 0,
					"_arrowOrigin": 0,
					"_arrowActor": null,
					"actor": {
						"style_class": "popup-menu-boxpointer popup-menu panel-menu",
						"reactive": true
					},
					"_container": {},
					"bin": {},
					"_border": {},
					"_xOffset": 0,
					"_yOffset": 0,
					"_xPosition": 0,
					"_yPosition": 0,
					"_sourceAlignment": 0.5,
					"_capturedEventId": 2774
				},
				"_openedSubMenu": null,
				"_signalConnections": [
					{
						"id": 1,
						"name": "open-state-changed",
						"disconnected": false
					},
					{
						"id": 2,
						"name": "sensitive-changed",
						"disconnected": false
					},
					{
						"id": 3,
						"name": "open-state-changed",
						"disconnected": false
					},
					{
						"id": 4,
						"name": "open-state-changed",
						"disconnected": false
					},
					{
						"id": 5,
						"name": "menu-closed",
						"disconnected": false
					},
					{
						"id": 6,
						"name": "sensitive-changed",
						"disconnected": false
					},
					{
						"id": 9,
						"name": "sensitive-changed",
						"disconnected": false
					},
					{
						"id": 10,
						"name": "open-state-changed",
						"disconnected": false
					},
					{
						"id": 11,
						"name": "sensitive-changed",
						"disconnected": false
					},
					{
						"id": 12,
						"name": "open-state-changed",
						"disconnected": false
					},
					{
						"id": 13,
						"name": "destroy",
						"disconnected": false
					},
					{
						"id": 14,
						"name": "sensitive-changed",
						"disconnected": false
					},
					{
						"id": 15,
						"name": "sensitive-changed",
						"disconnected": false
					}
				],
				"_nextConnectionId": 16
			},
			"active": false,
			"_activatable": true,
			"_sensitive": true,
			"indicator": {},
			"_signalConnections": [
				{
					"id": 1,
					"name": "activate",
					"disconnected": false
				},
				{
					"id": 2,
					"name": "active-changed",
					"disconnected": false
				},
				{
					"id": 3,
					"name": "sensitive-changed",
					"disconnected": false
				},
				{
					"id": 4,
					"name": "activate",
					"disconnected": false
				},
				{
					"id": 5,
					"name": "destroy",
					"disconnected": false
				}
			],
			"_nextConnectionId": 6,
			"_activeChangeId": 2,
			"_sensitiveChangeId": 3,
			"_activateId": 4,
			"_parentSensitiveChangeId": 14,
			"_popupMenuDestroyId": 5
		},
		"_indicatorLabel": {},
		"properties": null,
		"_signalConnections": [
			{
				"id": 1,
				"name": "activate",
				"disconnected": false
			}
		],
		"_nextConnectionId": 2
	}
}
~~~
