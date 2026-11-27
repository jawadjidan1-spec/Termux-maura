from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.label import Label
from kivy.uix.button import Button
from kivy.core.window import Window

class MayraApp(App):
    def build(self):
        Window.clearcolor = (0.04, 0.05, 0.15, 1)
        layout = BoxLayout(
            orientation='vertical',
            padding=30,
            spacing=20
        )
        layout.add_widget(Label(
            text='MAYRA AI',
            font_size=36,
            bold=True
        ))
        layout.add_widget(Label(
            text='Your Personal AI Assistant',
            font_size=18
        ))
        layout.add_widget(Button(
            text='START MAYRA',
            font_size=22
        ))
        return layout

MayraApp().run()
